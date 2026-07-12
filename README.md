# Painel de Indicadores — Saneamento Bauru

Painel interativo de monitoramento operacional, financeiro e de qualidade da Saneamento Bauru S.A., construído a partir do data warehouse `saneamento_bauru_mysql.sql` (período: janeiro a junho de 2026).

## Como usar

Abra o arquivo `saneamento_bauru_dashboard.html` em qualquer navegador (Chrome, Edge, Firefox, Safari). Não é necessário servidor, internet ou banco de dados rodando — todos os dados e bibliotecas estão embutidos no próprio arquivo.

## Estrutura do painel

| Seção | Conteúdo |
|---|---|
| Visão geral | Manômetros (perdas na distribuição, atendimento à água, tratamento de esgoto) + KPIs do mês mais recente |
| Atendimento | Volume por mês/categoria, cumprimento de SLA, status, canais, satisfação, ranking de bairros e tipos de ocorrência |
| Distribuição & perdas | Evolução das perdas, perdas por zona, ranking de bairros críticos, vazamentos reportados |
| Qualidade da água | Conformidade por parâmetro analisado, tendência mensal, ocorrências fora do padrão |
| Tratamento de esgoto (ETEs) | Volume tratado, eficiência de remoção (DBO/DQO/SS), conformidade CONAMA 430/2011 |
| Investimentos & obras | Desembolso mensal, investimento por categoria, progresso físico das obras |
| Financeiro | Receita e inadimplência por tipo de consumidor |
| Manutenção | Custo preventivo vs. corretivo por tipo de equipamento |
| Intervenções de rede | Ocorrências por tipo, material da tubulação e zona |

## Segmentações (filtros)

A barra de filtros no topo permite recortar os dados por:

- **Mês** e **Ano**
- **Categoria** (Água / Esgoto)
- **Bairro**
- **Tipo de ocorrência**
- **Zona**

Os filtros recalculam gráficos e tabelas em tempo real. Como nem toda tabela do DW possui todas as dimensões, um filtro só é aplicado às seções onde a dimensão existe:

- **Bairro / Zona / Tipo de ocorrência** afetam: Atendimento, Distribuição e Intervenções de rede.
- **Mês / Ano** afetam todas as seções.
- Qualidade da água, ETEs, Investimentos, Financeiro e Manutenção não têm recorte por bairro/zona no DW original, então respondem apenas a Mês/Ano.

Use "Limpar filtros" para voltar à visão completa.

## Origem dos dados

Todos os números vêm diretamente das 9 tabelas do DW, sem alteração de valores:
`indicadores_mensais`, `atendimentos`, `distribuicao_zonas`, `qualidade_agua`, `esgoto_etes`, `investimentos_obras`, `consumo_clientes`, `manutencao`, `intervencoes_rede`.

## Principais achados (jan–jun/2026)

- **Perdas subindo, investimento caindo**: perdas na distribuição foram de 23,1% (jan) a 25,9% (jun), enquanto o investimento mensal caiu para o menor valor do semestre (R$ 2,9 M em junho). A obra "Programa de redução de perdas — Zona Oeste" está com apenas 41% de execução.
- **Perdas parecem mais comerciais do que físicas**: vazamentos reportados caíram no período (441 → 436) enquanto as perdas subiram — os bairros com maior índice de perda têm poucos vazamentos registrados, sugerindo perda de faturamento (medição/ligação irregular) mais do que vazamento físico.
- **Pico atípico de manutenção corretiva em maio** (R$ 3,2 M, ~2x acima da média dos outros meses).
- **Tubulação de amianto** tem o maior custo médio por reparo (R$ 7.399), reflexo de rede mais antiga.
- **Satisfação do cliente em leve queda** (3,98 → 3,90) apesar do SLA estável (~90–91%), indicando que o cumprimento de prazo não é o único fator que pesa na percepção do cliente.

## Aspectos técnicos

- Arquivo único (HTML + CSS + JS + dados + Chart.js), sem dependências externas — funciona offline.
- Gráficos renderizados com [Chart.js](https://www.chartjs.org/) v4.4.4 (embutido).
- Dados armazenados como JSON linha-a-linha dentro do arquivo, agregados dinamicamente no navegador conforme os filtros aplicados.
- Compatível com desktop e mobile (menu lateral colapsa em telas pequenas).

## Limitações

- O painel reflete um recorte estático do DW (jan–jun/2026); novos meses exigiriam gerar um novo arquivo a partir de dados atualizados.
- Alguns cruzamentos (ex.: bairro × qualidade da água) não são possíveis porque o DW não relaciona essas dimensões entre si.
