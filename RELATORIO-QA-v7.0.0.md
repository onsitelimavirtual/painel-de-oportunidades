# Relatório de QA — Painel de Oportunidades Lima Virtual v7.0.0

**Data da validação:** 09/12/2026  
**Classificação:** release candidate técnico; não homologado comercialmente.

## Testes automatizados
- `node --test tests/*.test.mjs`: **26/26 aprovados**.
- `node --check` em todos os scripts e testes JavaScript: aprovado.
- Workflow YAML: análise sintática aprovada.

## QA comercial
- **18/22 verificações aprovadas**.
- 2 bloqueios críticos:
  1. Identificação legal do controlador ainda contém marcadores `[PREENCHER ...]`.
  2. Catálogo de empregos está fora da janela de atualização de oito horas.
- 2 alertas altos:
  1. Curadoria de concursos não revisada nos últimos 14 dias.
  2. Permanecem 5 concursos com prazo encerrado, sujeitos a revisão/arquivamento humano.

## QA de integridade
- **26/28 verificações aprovadas**.
- 2 falhas:
  1. `data/atualizacoes.json` está fora da janela de oito horas.
  2. `data/concursos.json` está fora da janela de oito horas.
- 3 alertas:
  1. Curadoria de concursos desatualizada.
  2. Nenhum concurso curado com prazo dentro do período avaliado.
  3. Cinco concursos com prazo informado encerrado.

## Verificação de fontes externas
Foi tentada uma atualização real dos feeds de emprego. As conexões externas falharam neste ambiente de execução, inclusive após as três tentativas previstas. O motor preservou o catálogo anterior, conforme projetado. Portanto, a atualização automática ainda precisa ser confirmada numa execução real do GitHub Actions, que possui ambiente de rede próprio.

## Melhorias verificadas na v7.0.0
- Retentativas limitadas a três chamadas por feed, com espera exponencial.
- Validação de conteúdo RSS antes do processamento.
- Agendamento quatro vezes ao dia: 00h17, 06h17, 12h17 e 18h17 (Brasília).
- Execução manual disponível por `workflow_dispatch`.
- Issue automática para falhas e fechamento após recuperação.
- Relatório de execução no GitHub Actions e retenção de relatórios QA por 30 dias.
- Publicação de dados bloqueada quando atualização ou QA de integridade falhar.
- ZIP de release no Actions somente quando testes, atualizações e ambos os QA forem aprovados.

## Ações necessárias antes da homologação
1. Preencher a identificação legal verdadeira do controlador e revisar Termos, Privacidade e Cookies.
2. Revisar e atualizar manualmente os concursos e prazos vencidos em fontes oficiais.
3. Publicar a versão no repositório e executar manualmente o workflow para validar a rede e as permissões.
4. Confirmar `ads.txt` e publisher ID na conta Google AdSense.
5. Testar o portal em Android e desktop.

**Conclusão:** a v7.0.0 implementa e testa as melhorias de automação, mas não deve ser considerada comercialmente homologada até que os bloqueios acima sejam resolvidos.
