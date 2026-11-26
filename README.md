# Plataforma de Cursos

Plataforma do projeto **Plágio: não copie essa ideia**, da UTFPR Ponta Grossa.
Alunos acompanham aulas, materiais, avaliações e certificados. Professores gerenciam
suas turmas e administradores mantêm usuários, cursos e ofertas.

Esta é a exportação candidata `goal22-rc.1-export.1`. O [registro da versão](RELEASE.md)
reúne origem, inventário, resultados e pendências de homologação.

## Instalação e execução local

Requisitos: Node.js 20, npm, Docker Engine com Compose v2.24.4 ou mais recente, Bash
e Python 3 para as verificações documentais e a recuperação.

```bash
npm ci
cp -n .env.example .env
cp -n .env.test.example .env.test
chmod 600 .env .env.test
```

Preencha os placeholders dos dois arquivos com valores próprios. O detector de
similaridade permanece desabilitado por padrão. A integração tem rotas e contratos
para um serviço externo, configurável quando a instituição optar por usá-lo.

Na primeira instalação local, use um projeto Docker dedicado com a porta 33307 livre:

```bash
docker compose -p plataforma-plagio-cursos-dev --env-file .env \
  -f compose.yaml -f compose.local-db.yaml up -d --wait db
npm run db:identity:verify
npm run db:dev:setup
npm run db:migrate -- --baseline-existing=011
npm run db:schema:validate
npm run db:dev:seed
npm start
```

O baseline acima adota o schema do volume novo que o Compose local inicializou.
Em um volume com ledger, use `npm run db:migrate`. O seed é opcional e requer
`CANONICAL_SEED_PASSWORD`. Abra `http://localhost:3000`. Veja os passos para banco
existente e identidade no [guia de instalação](docs/getting-started/installation.md).

## Testes

```bash
npm run lint
npm test
npm run build
docker compose -p plataforma-plagio-cursos-dev --env-file .env \
  -f compose.yaml -f compose.local-db.yaml stop db
npm run test:integration
npx playwright install --with-deps chromium firefox webkit
npm run test:e2e:all -- --project=chromium
npm run test:e2e:all -- --project=firefox-critical
npm run test:e2e:all -- --project=webkit-critical
```

O runner de integração inicia seu próprio MySQL descartável na porta 33307. O E2E
inicia uma pilha descartável com MySQL privado e expõe a aplicação só no loopback.
O [guia de testes](docs/testing/overview.md) inclui os comandos de migrations, segurança e CI.

## Operação

- [Preparar e implantar uma revisão aprovada com Docker e Caddy](docs/operations/production-release.md)
- [Capturar backup e ensaiar a recuperação de MySQL, materiais e certificados](docs/operations/backup-and-restore.md)
- [Consultar arquitetura, API, regras acadêmicas, migrations e segurança](docs/index.md)

A autoria e a proveniência dos ativos institucionais estão registradas na página da
equipe e no [aviso dos ativos](src/public/assets/institucional/README.md). O pacote
declara a licença ISC em seus metadados.
