# Manifesto de bootstrap

O [manifesto sintético](manifest.json) exercita o importador versão 1 e documenta a
estrutura esperada. Ele contém nove aulas, referências fictícias de material e duas
avaliações indisponíveis. Os testes criam as dependências descartáveis de que precisam.

Para uma importação real, prepare um manifesto versão 1 em diretório privado fora
do Git. Providencie nesse diretório os materiais autorizados e as fontes de avaliação
esperadas pelo manifesto. Mantenha a estrutura, as ordens, os papéis, as datas e os
checksums conferidos pela instituição. Revise acesso, materiais pendentes, plano
pedagógico e gabaritos com a equipe responsável. O importador conserva a turma
`FECHADA` e guarda PDFs aceitos em storage privado.

Para ver o relatório da fixture com um diretório vazio:

```bash
materiais_demo=$(mktemp -d)
npm run production:bootstrap -- --manifest=production-content/manifest.json --materials="$materiais_demo"
rmdir "$materiais_demo"
```

O importador de produção exige um manifesto privado explícito. O operador confirma
separadamente os e-mails do administrador e do professor com `BOOTSTRAP_ADMIN_EMAIL`
e `BOOTSTRAP_TEACHER_EMAIL`. Veja os comandos e os critérios operacionais no
[runbook de produção](../docs/operations/production-release.md).
