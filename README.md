# Painel de Oportunidades Lima Virtual — Versão 7.0.0

**Modelo oficial:** portal gratuito, aberto ao público e monetizado por Google AdSense.  
**Projeto:** Lima Virtual.  
**Base:** evolução da versão 6.0.0, mantendo o portal estático e a curadoria humana dos concursos.

## 1. Objetivo
A v7.0.0 amplia a automação operacional sem transformar manchetes em vagas ou editais confirmados. O portal continua gratuito, sem cadastro de candidato, cobrança ou coleta de currículo.

**Status:** release candidate técnico; homologação comercial pendente.

## 2. Melhorias implementadas
- Retentativas automáticas (até 3 tentativas por feed) para falhas transitórias.
- Espera exponencial com variação limitada entre tentativas.
- Validação de resposta RSS antes do processamento.
- Quatro execuções diárias: 00h17, 06h17, 12h17 e 18h17 (Brasília; o GitHub pode atrasar).
- Execução manual pelo GitHub Actions (`workflow_dispatch`).
- Resumo de cada execução no painel de Actions.
- Issue automática para acompanhar falhas; fechamento após recuperação.
- Relatórios QA arquivados por 30 dias.
- Publicação condicionada ao sucesso das atualizações e do QA de integridade.
- ZIP de release condicionado ao sucesso dos testes, atualizações e QA comercial/de integridade.

## 3. Funcionalidades preservadas
Pesquisa e filtros de vagas; favoritos locais; visualização em cartões/lista; inclusão manual; importação/exportação; catálogo curado de concursos; manchetes para revisão; guia de carreira; projetos autorais; documentos legais; consentimento de cookies; `ads.txt`.

## 4. Política de atualização responsável
- Empregos: manchetes indexadas pelo Google Notícias, não confirmação de vaga ativa.
- Concursos: registros principais continuam em curadoria manual e fontes oficiais. Manchetes descobertas não viram editais automaticamente.
- Se todas as fontes falharem, o arquivo anterior é preservado.
- Falhas parciais são registradas e submetidas ao QA.
- Prazos vencidos exigem revisão humana; não são apagados automaticamente.

## 5. Agendamento e monitoramento
O workflow executa em UTC 03:17, 09:17, 15:17 e 21:17, equivalentes a 00:17, 06:17, 12:17 e 18:17 em Brasília (UTC-3). O GitHub não garante execução no minuto exato.

Execução manual: repositório → **Actions** → **Atualizar oportunidades e executar QA de integridade** → **Run workflow**.

Quando uma rotina falha, o workflow cria/atualiza a issue **[Automação] Falha na atualização do Painel**. Uma execução completa bem-sucedida fecha essa issue. Isso depende de Actions habilitado e permissão `issues: write` permitida pela organização/repositório.

## 6. Arquitetura
| Caminho | Responsabilidade |
|---|---|
| `index.html` | Portal público |
| `termos.html`, `privacidade.html`, `cookies.html` | Documentos legais |
| `ads.txt` | Declaração de vendedor autorizado |
| `data/atualizacoes.json` | Referências de emprego |
| `data/concursos-curados.json` | Curadoria manual |
| `data/concursos.json` | Catálogo e manchetes para revisão |
| `data/qa-status.json` | Relatório de integridade |
| `data/commercial-qa.json` | Relatório comercial |
| `scripts/atualizar.mjs` | Atualização de empregos |
| `scripts/atualizar-concursos.mjs` | Descoberta de manchetes |
| `scripts/lib/retry.mjs` | Retentativas compartilhadas |
| `scripts/qa-integridade.mjs` | QA dos catálogos |
| `scripts/qa-comercial.mjs` | QA comercial |
| `tests/` | Testes automatizados |
| `RELATORIO-QA-v7.0.0.md` | Resultados desta validação e pendências |

## 7. Testes locais
Requisito: Node.js 20 ou superior.
```bash
node --test tests/*.test.mjs
node scripts/qa-comercial.mjs
node scripts/qa-integridade.mjs
```

## 8. Pendências para homologação
- Preencher identificação real do controlador e revisar os textos jurídicos.
- Confirmar publisher ID e `ads.txt` diretamente na conta AdSense.
- Revisar manualmente concursos, prazos e retificações.
- Validar execução real no GitHub Actions e permissões.
- Testar em Android e desktop.
- Revisar contador de acessos e fornecedores/termos de privacidade.

Canal informado: **onsite.limavirtual@gmail.com**. O e-mail não substitui identificação legal do controlador, CPF/CNPJ ou endereço quando aplicáveis.

## 9. Segurança e limites
O portal continua estático e público. Não inserir tokens, chaves, senhas ou dados pessoais no HTML/JavaScript/repositório. O editor local não é painel administrativo autenticado.

**Não declarar homologação comercial até resolver os bloqueios do QA e as validações externas.**
