# Deploy

Use o [runbook de release](production-release.md) para aprovar a revisão e configurar
`compose.production.yaml`. A instalação inicial aplica migrations sobre banco vazio.

A stack de publicação contém Caddy, Node e MySQL 8.4 com volumes privados. O MySQL não tem
porta pública. O procedimento usa uma revisão aprovada e configuração externa; não executa
seeds demonstrativos em produção.

## Preparação

Em VPS Linux com Docker Engine e Compose v2.24.4 ou mais recente, configure DNS,
portas 80/443 e o arquivo privado `.env.production` a partir do template. Defina
`APP_ENV=production`, banco `plataforma_cursos`, identidade `plataforma_cursos_prod`,
domínio, HTTPS, JWT e credenciais MySQL próprios. O detector fica desabilitado.

Use os dois arquivos Compose em todos os comandos de produção:

```bash
dc() { docker compose --env-file .env.production -f compose.yaml -f compose.production.yaml "$@"; }
dc config --quiet
dc build app
dc up -d --wait db
dc run --rm --no-deps -e ALLOW_PRODUCTION_MIGRATIONS=I_UNDERSTAND app npm run db:migrate
dc run --rm --no-deps app npm run db:migrate:status
dc run --rm --no-deps app npm run db:schema:validate
```

A imagem executa como usuário `node` e verifica `/readyz`. Após validar schema e
identidade, crie a primeira conta pelo bootstrap com senha no prompt oculto,
conforme o [runbook de produção](production-release.md). Inicie `dc up -d app caddy`
depois de conferir a configuração e obter aprovação operacional.

## Atualização

1. Capture e valide [backup coordenado](backup-and-restore.md) com a revisão antiga.
2. Prepare a revisão/imagem aprovada e uma janela sem escritas para mudanças de schema.
3. Pare o serviço app, aplique migrations e valide contrato/status.
4. Recrie app/Caddy e execute os checks de aceite abaixo.

```bash
dc build app
dc stop app
dc run --rm --no-deps -e ALLOW_PRODUCTION_MIGRATIONS=I_UNDERSTAND app npm run db:migrate
dc run --rm --no-deps app npm run db:migrate:status
dc run --rm --no-deps app npm run db:schema:validate
dc up -d app caddy
```

Pare a sequência se algum passo falhar; não reabra tráfego com contrato inconsistente.
Rollback de código só é seguro se compatível com schema atual. Não existe migration down:
se incompatível, restaure o conjunto validado em manutenção.

## Staging e aceite

Staging usa `.env.staging`, banco/identidade `plataforma_cursos_staging` e
`-f compose.yaml -f compose.staging.yaml` em todos os comandos correspondentes.
O override usa Caddy de staging, Basic Auth e entrega de e-mail desabilitada por padrão.
Scripts `provision_azure_staging.sh`, `bootstrap_azure_vm.sh`, `package_staging_bundle.sh`
e `deploy_staging.sh` apoiam esse ambiente; revise destino/configuração antes de executar.
Basic Auth da borda é separado da sessão da aplicação.

Valide HTTPS, healthz, readyz, login, CSRF, perfis/ownership, uma leitura privada de PDF,
jornada acadêmica e validação de certificado existente. Confirme persistência após recriação,
backup/RPO e ausência de secrets nos diagnósticos. Para testar recuperação de senha real,
entrega de e-mail deve estar habilitada. Registre data, revisão e ambiente da validação.

```bash
dc ps
dc logs --tail=200 app caddy
```

Este guia não afirma que staging/produção foram reimplantados ou revalidados nesta consolidação.
