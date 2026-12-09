# QA e homologação — Painel de Oportunidades v7.0.0

## Comandos
```bash
node --test tests/*.test.mjs
node scripts/qa-comercial.mjs
node scripts/qa-integridade.mjs
```

## Critérios adicionais da v7
- Quatro agendamentos diários em UTC.
- Execução manual pelo `workflow_dispatch`.
- Até três tentativas por feed.
- Validação de resposta RSS antes do parsing.
- Issue automática para falhas e fechamento após recuperação.
- Publicação condicionada ao sucesso das atualizações e do QA de integridade.
- ZIP condicionado ao sucesso do QA comercial e de integridade.

## Pendências externas
Identificação legal do controlador e revisão jurídica; confirmação do AdSense; revisão humana dos concursos; execução real no GitHub Actions; testes reais em Android e desktop.

**Status:** release candidate até resolver as pendências externas.
