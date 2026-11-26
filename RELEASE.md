# Exportação goal22-rc.1-export.1

**Estado em 26/11/2026. Candidata com homologação pendente.**

## Origem e estado do Goal 22

| Campo | Valor |
| --- | --- |
| Repositório de origem | [DanielKulique/plataforma_cursos](https://github.com/DanielKulique/plataforma_cursos) |
| Commit original | [`c78e61076942a37053edbfb4e45760163fed8219`](https://github.com/DanielKulique/plataforma_cursos/commit/c78e61076942a37053edbfb4e45760163fed8219) |
| Tag original | [`goal22-rc.1`](https://github.com/DanielKulique/plataforma_cursos/tree/goal22-rc.1) |
| Versão exportada | `goal22-rc.1-export.1` |
| Versão npm preservada | `site-curso@1.0.0` |
| Destino indicado | [DanielKulique/Plataforma-Plagio-Cursos](https://github.com/DanielKulique/Plataforma-Plagio-Cursos) |

O commit selecionado é o mais recente com a homologação completa **da rodada
controlada da RC** comprovada. A tag e a `main` remota da origem apontam para
ele. A árvore de trabalho local da origem estava em outro commit e continha
alterações de desenvolvimento.

- **Goal 22.** A tag registra `CANONICAL_RELEASE_CANDIDATE_READY`. Os dois jobs
  do mesmo SHA passaram em uma tentativa. O WebKit direcionado cobriu 13 telas
  em seis larguras (78 combinações). A suíte completa passou em 784 unitários,
  282 integrações, 32 E2E por navegador, migrations 001–016, restore, lint e build.
  A tag registra zero P0/P1 naquela rodada. [CI controlada](https://github.com/DanielKulique/plataforma_cursos/actions/runs/42139226996)
- **Goal 23.** A promoção à `main` disparou nova CI no mesmo SHA. O Firefox
  parou em 31/32, com timeout de navegação no cenário responsivo. O WebKit
  completo e o build final daquela execução ficaram sem resultado.
  [CI automática da main](https://github.com/DanielKulique/plataforma_cursos/actions/runs/42225134622)
- **Revisões posteriores.** Goal 24 falhou no Firefox. Goal 25 falhou na etapa
  de testes completos. O ramo local de remediação `d7dd2cc` tem validação
  focada e decisão de implantação NO-GO. A exportação deriva da RC marcada.
  [CI Goal 24](https://github.com/DanielKulique/plataforma_cursos/actions/runs/42284368691)
  [CI Goal 25](https://github.com/DanielKulique/plataforma_cursos/actions/runs/42679437488)

## Escopo e inventário

| Caminho | Conteúdo e motivo |
| --- | --- |
| `index.js`, `src/api/`, `src/config/`, `src/middlewares/`, `src/services/`, `src/utils/` | Servidor, API, autorização, regras acadêmicas, contratos e controles de segurança. |
| `src/public/`, `src/assets/` | Páginas públicas, Sala Virtual, painéis de professor e administrador, assets institucionais, PDFs públicos de referência e recursos de certificados. |
| `mysql/schema.sql`, `mysql/init/`, `mysql/migrations/` | Schema canônico, identidade de ambiente e todas as migrations 001–016 com bytes originais. |
| `package.json`, `package-lock.json` | Dependências reproduzíveis pelo lockfile, comandos de desenvolvimento, qualidade e operação. |
| `Dockerfile`, `compose*.yaml`, `Caddyfile*`, `.env*.example`, `deploy/systemd/` | Montagem da imagem, serviços, proxy, isolamento, configuração, timers e monitoramento. |
| `scripts/` | Inicialização, diagnóstico, bootstrap, migrations, seeds controlados, validação, backup local/offsite, restauração e empacotamento. |
| `.github/workflows/ci.yml`, `src/__tests__/`, `tests/`, configurações Jest, Playwright e ESLint | Suítes unitárias, integração, E2E e restauração. Inclui arquivos sintéticos, inclusive PDFs de teste. |
| `production-content/` | Descrição e fixture sintética do manifesto. Os CLIs aceitam manifesto privado montado e conferência explícita dos e-mails operacionais. |
| `docs/`, `README.md`, `RELEASE.md` | Instalação, produto, API, arquitetura, segurança, migrations, operação, recuperação e critérios de aceite. |

Foram excluídos os diretórios `docs/screenshots/`, `docs/engineering/history/`,
`docs/engineering/evidence/`, `docs/engineering/goals/` e relatórios de revisão
datados. A documentação vigente conserva o contrato de questões e o validador
documental. Foram excluídos modelos de banco obsoletos (`mysql/estruturaprojeto`,
`mysql/site_cursos_db.mwb`), scripts de capturas e amostras visuais e seeds e
testes manuais legados já substituídos pela automação atual.

A extração partiu dos blobs do commit. Histórico Git, configurações locais,
dependências instaladas, volumes, bancos, backups, logs, coberturas, credenciais
e arquivos de usuários ficaram fora da exportação. Também foram excluídos os
retratos e links privados da página da equipe, os inventários de conteúdo real e
o manifesto com contas, gabaritos e fontes privadas. Créditos institucionais,
referências bibliográficas, marcas e avisos de proveniência permanecem.

O detector mantém a API, as validações, os clientes HTTP, o schema e os testes
com dublês. Motor, modelos, índices, infraestrutura experimental e a migration
manual `scripts/migrate_detector_contextual_dev.js` ficam fora. A flag fica desligada
nos templates e no runtime Docker. Os testes de contrato ativam a capacidade no
contexto dos dublês.

### Comparação de integridade

A comparação com a árvore da tag usou o hash dos bytes e a permissão executável
de cada arquivo. Dos 747 arquivos no commit original, 429 foram preservados
integralmente, 36 foram adaptados, 282 foram excluídos e este registro foi incluído,
totalizando 466 arquivos. `index.js`, backend, autorização, regras acadêmicas,
schema, migrations, lockfile e testes E2E conservam seus bytes originais. Na
interface pública, as mudanças de código se concentram na página da equipe e
na folha de estilos institucional. Os ajustes operacionais e de teste cobrem
isolamento dos volumes, bootstrap privado, CI no destino e fixtures.

## Requisitos e funcionalidades

Node.js 20 e npm, Docker Engine com Compose v2.24.4 ou posterior, MySQL 8.4, Caddy
2.8, Bash, Python 3 e ferramentas GNU para os scripts operacionais. A suíte E2E
requer os três browsers Playwright e suas bibliotecas de sistema. Produção exige
domínio/HTTPS, configuração externa, credenciais próprias e armazenamento privado.

Inclui cadastro, autenticação com cookie e CSRF, papéis e
autorização por turma, catálogo, matrícula e rematrícula, aulas, materiais privados,
progresso, autoria e correção de avaliações, prova final, certificação em PDF,
validação pública, gestão administrativa e recuperação de banco e storage.

O metadado do pacote declara ISC. O commit de origem não traz arquivo `LICENSE`
autônomo. Atribuição e proveniência dos ativos constam na página da equipe e no
[aviso de ativos institucionais](src/public/assets/institucional/README.md).

## Validação independente

A partir deste diretório, com Node 20.20.1, npm 10.8.2, Docker
29.1.3, Compose 2.40.3 e bancos, contas e arquivos sintéticos criados para os testes.

| Verificação | Resultado |
| --- | --- |
| `npm ci` | Instalação limpa pelo lockfile. |
| Lint, build de assets e migrations | Lint e build aprovados. 13 unitários e seis integrações de migrations aprovados dentro das suítes. |
| Desenvolvimento do zero | Schema local, baseline, seed e `/healthz`/`/readyz` aprovados em Compose e Node local. |
| Jest unitário | 76 suítes, 785 testes aprovados. |
| Jest de integração | 21 suítes, 282 testes aprovados no MySQL isolado. O template e as fixtures foram alinhados com a suíte após a primeira execução. |
| Recorte de segurança | 8 suítes, 95 testes aprovados. |
| MySQL Docker | Migrations 001–016 em DB vazio, reaplicação NO-OP, ledger, schema e identidade aprovados. |
| Docker e Caddy | Build limpo, runtime sem root e HTTPS interno passando por `/healthz` e `/readyz`. Caddyfile de staging também validado. |
| Backup local | Script real verificou dump, storage, manifesto e checksums, marcou GOOD e retomou o app. |
| Restore isolado | 14 testes de configuração e cinco testes Docker passaram, com dados sintéticos e preservação de sentinela. |
| Chromium | 32/32, sem falhas, skips, flakies ou retries. |
| Firefox | 31/32 na primeira execução. A matriz de perfis parou em `loading` numa tela de avaliações acessada como administrador. O caso passou isoladamente e a segunda suíte completa, executada sem outras suítes em paralelo, passou 32/32 sem retries. |
| WebKit | 32/32, sem falhas, skips, flakies ou retries. |
| WebKit direcionado | Uma aprovação em 78 combinações, sem skips, flakies ou retries. |
| Documentação | 34 documentos, 141 links locais e 87 operações HTTP conferidos sem erros. |
| Segredos | Gitleaks 8.30.1 e revisão de templates e arquivos privados. Dois alertas eram valores fictícios de `Idempotency-Key` em testes de integração. Nenhum segredo real identificado. |

O primeiro WebKit local encontrou uma biblioteca de sistema faltante. As
bibliotecas Ubuntu necessárias foram extraídas para a cópia descartável do
navegador usada nos novos testes. As suítes usam o mesmo inventário do Goal 22,
com zero retries e dublês para serviços externos.

## Pendências e limites

- Confirmar a estabilidade do Firefox e a CI do commit de exportação no destino.
  A falha local na matriz de perfis e a anterior na navegação responsiva são
  ocorrências distintas. A causa da intermitência permanece aberta.
- Tratar ou obter aceitação institucional dos alertas de dependências.
  Em 26/11/2026, `npm audit` apontou 18 alertas (14 moderados, três altos e
  um crítico); cinco em runtime (dois moderados, dois altos, um crítico).
  O lockfile e as versões foram preservados.
- Revisar as remediações posteriores ao Goal 22 antes do aceite de segurança.
  Aprovar os digests das imagens de produção, que hoje usam tags móveis.
- Homologar ambiente, Caddy com domínio real, e-mail, backup offsite, recuperação
  e conteúdo pedagógico em staging. O ensaio local usou TLS interno, backup local
  e fixtures. A turma real depende do manifesto e dos materiais autorizados, e
  permanece fechada durante o bootstrap.
- Confirmar autorização institucional para distribuição dos ativos de terceiros
  e formalização da licença antes de publicação pública.

## Envio ao repositório de destino

O destino já tem uma `main` com um README. Com autorização de publicação, envie
o commit raiz isolado a uma nova branch para revisão:

```bash
cd /mnt/disco/projetoSite/plataforma_cursos_release
git remote -v
git push -u origin HEAD:refs/heads/release/goal22-rc.1-export.1
```

O Git local usa a URL HTTPS do destino. O comando cria uma branch independente
e preserva o histórico que já existe na `main`.
