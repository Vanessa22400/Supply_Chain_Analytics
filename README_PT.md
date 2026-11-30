# Supply Chain Analytics: Previsão de Demanda, Otimização de Estoques e Agentic AI

*Um estudo de caso de varejo que combina previsão de demanda, pesquisa operacional e agentes de IA para apoiar decisões de estoque.*

**Autora:** Vanessa Donato  
**Dados:** 180.519 linhas de pedidos · 53 colunas originais  
**Ferramentas:** Python · Google Colab · Pandas · NumPy · Statsmodels · PuLP · MLflow · Matplotlib · Seaborn · LangChain · LangGraph · Gemini API · LangSmith  
**Métodos:** Análise Exploratória de Dados (EDA) · Previsão de Demanda · Validação Walk-Forward · Programação Linear Inteira · Simulação de Monte Carlo · Segmentação RFM · Análise de Rentabilidade · Avaliação de Respostas de LLMs · Tool Calling · Orquestração de Agentes · What-if Analysis · Agent Evaluation · LLM Observability

**[Notebook do Agente de IA](notebooks/supply_chain_ai_agent.ipynb)** · **[Análise Original: Disponível Mediante Solicitação](notebooks/NOTEBOOK_ACCESS.md)**  
🌐 **[English version](README.md)**

---

## Principais Resultados

| Área | Resultado | Relevância para o negócio |
|---|---|---|
| Previsão de demanda | **7,4% de WAPE** | Métodos selecionados por produto, frente a **9,9%** do modelo Naive |
| Otimização de estoques | **50,2% de economia potencial** | Custo simulado de reposição reduzido de **US$ 6.538,60** para **US$ 3.253,50** |
| Alocação de estoque | **120 unidades transferidas + 65 compradas** | Plano de reposição para **185 unidades em falta** no cenário simulado |
| Risco de demanda | **91,3%** | Percentual de cenários de Monte Carlo com pelo menos uma falta de estoque |
| Retenção de clientes | **77,1% da receita** | Participação dos segmentos Champions e At-Risk High Value na receita de pedidos concluídos |
| Perdas de rentabilidade | **US$ 1,26 milhão em perdas brutas** | Lucro negativo em **18,6%** das linhas de pedidos concluídos |
| Agentic AI | **4 ferramentas analíticas** | Consulta em linguagem natural a previsões, estoques, otimização e simulação de risco |
| Avaliação do agente | **5/5 testes aprovados** | Em cada verificação automatizada: seleção de ferramentas, parâmetros e tratamento da execução |

*Importante: os volumes de estoque, custos de reposição, economias e cenários de risco são simulados. Os resultados de clientes e rentabilidade são observações dos dados históricos. O desempenho do método de previsão selecionado foi avaliado no mesmo período de 20 semanas usado para escolher os modelos; portanto, a acurácia apresentada pode ser otimista.*

---

## Contexto de Negócio

Operações de varejo precisam equilibrar demanda, disponibilidade de produtos, custos de transporte e decisões de reposição entre diferentes mercados. Comprar mais estoque pode resolver faltas locais, mas também gerar custos desnecessários quando outras regiões possuem produtos excedentes.

Com base em registros históricos de transações de varejo, o projeto investiga como métodos analíticos podem apoiar essas decisões. **A otimização de estoques é o problema central**, enquanto retenção de clientes e rentabilidade são abordadas como desafios complementares.

O agente de IA amplia o fluxo de planejamento de estoques ao permitir consultas em linguagem natural e análise dinâmica de cenários com os modelos analíticos existentes.

### Três Perguntas de Negócio

1. **Planejamento de estoques:** Como redistribuir os produtos disponíveis e reduzir o custo necessário para atender à demanda prevista?
2. **Retenção de clientes:** Quais segmentos devem ser priorizados em iniciativas de fidelização e reengajamento?
3. **Perdas de rentabilidade:** Onde se concentram as transações com lucro negativo e o que deve ser investigado primeiro?

### Panorama dos Problemas de Negócio

![Panorama dos Problemas de Negócio](images/business_problem_overview.png)

*Os dados históricos mostram 57,3% de linhas de pedidos com entrega atrasada, 55,3% de clientes com apenas uma compra concluída e 18,6% de linhas de pedidos concluídos com lucro negativo. O benchmark de previsão e o desequilíbrio de estoque são elementos da modelagem, não indicadores observados dos armazéns da empresa.*

---

## Dados e Escopo da Análise

A base utilizada contém **180.519 linhas de pedidos** e **53 colunas originais**, com informações sobre produtos, clientes, pedidos, vendas, lucro e entregas.

Esses registros sustentam o diagnóstico histórico do negócio. Para o planejamento de estoques, porém, **não estão disponíveis saldos reais de armazéns, preços de aquisição dos fornecedores nem custos de transferência entre regiões**. Por isso, esses elementos foram definidos como hipóteses explícitas, e não apresentados como dados operacionais reais.

A etapa de previsão de demanda concentra-se em **cinco produtos**. Na POC de otimização, parte das previsões é distribuída entre **quatro regiões selecionadas**. As análises RFM e de rentabilidade consideram somente pedidos com status **COMPLETE**, para trabalhar com transações confirmadas como concluídas.

## Fluxo Analítico

```text
Preparação e validação dos dados
    → Diagnóstico do negócio e EDA
    → Previsão de demanda por produto
    → Distribuição da demanda prevista entre regiões
    → Otimização de estoques e comparação de custos
    → Simulação de Monte Carlo e análise de risco
    → Segmentação RFM e análise de rentabilidade
    → Recomendações de negócio e entregáveis reutilizáveis
    → Agente de IA: Tool Calling, LangGraph, análise de cenários e avaliação
    → Rastreamento de execuções com LangSmith
```

---

## 1. Diagnóstico do Negócio e Análise Exploratória

A análise histórica identificou desafios operacionais e financeiros relevantes:

- **57,3% das linhas de pedidos** estavam associadas a entregas atrasadas. As taxas mensais de atraso foram relativamente estáveis, sugerindo que o problema não se limitava a um pico sazonal.
- **55,3% dos clientes com pedidos concluídos** realizaram apenas uma compra no período observado.
- **18,6% das linhas de pedidos concluídos** apresentaram lucro negativo.

Os atrasos de entrega são observações dos registros históricos, mas **os dados não permitem concluir que tenham sido causados por falta de estoque**. O modelo de otimização desenvolvido posteriormente é um exercício de planejamento simulado e independente dessa hipótese causal.

---

## 2. Previsão de Demanda

Foram analisados cinco produtos de alto volume, utilizando **143 semanas completas** de histórico de vendas, após a exclusão de duas semanas incompletas nas extremidades da série. As últimas **20 semanas** foram reservadas para avaliação *walk-forward*, com previsões de uma semana à frente.

### Demanda Histórica por Produto

![Demanda Semanal por Produto](images/weekly_product_demand.png)

*As vendas semanais foram agregadas por produto para evitar que diferenças na cobertura histórica das regiões fossem confundidas com mudanças reais na demanda.*

### Comparação dos Modelos de Previsão

| Método de previsão | WAPE geral |
|---|---:|
| Naive | 9,9% |
| Média Móvel de 4 Semanas (MA4) | 8,2% |
| Suavização Exponencial Simples (SES) | 7,5% |
| **Melhor método selecionado por produto** | **7,4%** |

SES teve o melhor desempenho para quatro produtos, enquanto MA4 apresentou o menor erro para *O'Brien Life Vest*. A abordagem final combinou o método mais preciso para cada produto.

![Demanda Real vs. Prevista](images/actual_vs_forecast.png)

*Comparação da demanda real com a prevista ao longo das 20 semanas de avaliação. Oscilações repentinas continuam sendo difíceis de capturar, mesmo com um erro agregado relativamente baixo.*

A previsão final para a semana seguinte totalizou **1.796 unidades** considerando todas as regiões registradas. Em seguida, a participação histórica de cada região nas vendas dos produtos foi utilizada para distribuir **818 unidades** entre as quatro regiões do cenário de planejamento. Essa distribuição é uma **hipótese operacional, não uma previsão regional validada de maneira independente**.

**Limitação da validação:** o WAPE de 7,4% foi obtido no mesmo período usado para selecionar os melhores métodos. É um resultado útil para comparar modelos, mas seria necessário um período de teste independente para estimar seu desempenho futuro de forma menos sujeita a otimismo.

---

## 3. Otimização de Estoques e POC de Reposição

### Cenário de Planejamento Simulado

A demanda regional estimada a partir das previsões foi comparada com disponibilidades hipotéticas de estoque:

| Indicador de estoque | Unidades |
|---|---:|
| Demanda prevista nas quatro regiões | 818 |
| Estoque disponível simulado | 753 |
| Faltas brutas de estoque | **185** |
| Excedentes brutos de estoque | **120** |
| Compras mínimas após redistribuição viável | **65** |

Um modelo de **Programação Linear Inteira**, desenvolvido com PuLP, minimiza os custos adicionais de compra e transferência, atendendo à demanda de cada produto e região. Os custos de aquisição e as rotas são simulados; as transferências permitidas devem respeitar o horizonte de planejamento de uma semana.

### Apenas Compras vs. Reposição Otimizada

| Estratégia | Transferências | Compras | Custo simulado |
|---|---:|---:|---:|
| Apenas compras | 0 | 185 | **US$ 6.538,60** |
| Plano otimizado | **120** | **65** | **US$ 3.253,50** |

**Economia potencial: US$ 3.285,10 (50,2%)**, sob as premissas modeladas.

O plano recomenda transferir **62 unidades da América do Sul para a América Central** e **58 unidades do Norte da Europa para a Europa Ocidental**. As quantidades e os custos são ilustrativos: não representam instruções para armazéns reais nem economias efetivamente realizadas.

### POC de Otimização Reutilizável

A lógica de otimização foi organizada em uma função reutilizável, que recebe dados de estoque, custos de compra e rotas de transferência. A validação reproduziu a solução original, incluindo o custo total de **US$ 3.253,50**, **120 unidades transferidas** e **65 unidades compradas**.

A POC exporta seis arquivos CSV: `inventory_scenario.csv`, `purchase_costs.csv`, `transfer_routes.csv`, `transfer_plan.csv`, `purchase_plan.csv` e `cost_summary.csv`.

Esses arquivos permitem consultar as premissas e as decisões recomendadas sem depender apenas dos resultados exibidos no notebook.

---

## 4. Simulação de Monte Carlo e Análise de Risco

O plano otimizado foi testado sob incerteza de demanda por meio de **1.000 cenários simulados**, construídos com base nos erros históricos das previsões.

- **91,3%** dos cenários apresentaram pelo menos uma falta de estoque.
- A falta média foi de **27,4 unidades**, com percentil 90 de **56 unidades**.
- O custo médio hipotético de reposição emergencial foi de **US$ 1.252,91**.

Esses resultados mostram por que um plano de menor custo, baseado apenas em previsões pontuais, também precisa ser avaliado quanto à exposição a riscos. A simulação utiliza premissas simplificadas e **não indica que essas faltas ou despesas tenham ocorrido nas operações reais**.

---

## 5. Análise de Retenção de Clientes

A segmentação RFM utilizou **21.716 pedidos concluídos** de **12.523 clientes**, considerando recência, frequência de compra e valor monetário.

- **44,7%** desses clientes realizaram pelo menos dois pedidos concluídos.
- **Champions:** 18,9% dos clientes, responsáveis por **36,0%** da receita de pedidos concluídos.
- **At-Risk High Value:** 27,3% dos clientes, responsáveis por **41,1%** da receita de pedidos concluídos.
- Juntos, esses dois segmentos representaram **77,1% da receita**.

![Segmentação RFM de Clientes](images/rfm_segments.png)

*Participação dos segmentos na base de clientes versus participação na receita. O rótulo “At-Risk” descreve a recência histórica de compra e não significa abandono confirmado.*

Os resultados sugerem priorizar o reengajamento de clientes historicamente valiosos, fortalecer a fidelização dos *Champions* e incentivar a segunda compra entre consumidores que compraram apenas uma vez recentemente.

---

## 6. Análise de Perdas de Rentabilidade

Entre **59.491 linhas de pedidos concluídos**, **11.079 (18,6%)** registraram lucro negativo, totalizando **US$ 1.264.213,06** em perdas brutas. Esse valor equivale a **48,9%** do lucro positivo bruto das demais transações.

As cinco categorias com maiores perdas concentraram **60,9%** das perdas brutas totais. *Fishing* apresentou o maior valor individual entre as categorias (**US$ 235.616,63**).

Faixas de desconto mais elevadas apresentaram taxas ligeiramente maiores de lucro negativo e margens menores, mas as diferenças foram modestas. Trata-se de **uma associação descritiva, não de evidência de que os descontos tenham causado as perdas**. Além disso, as perdas brutas observadas não devem ser interpretadas como valores necessariamente recuperáveis.

---

## 7. Agente de IA para Apoio à Decisão

Os modelos de previsão, otimização de estoques e análise de risco do projeto original foram integrados a um **agente de IA funcional com LangChain, LangGraph e a API do Gemini (gemini-3.1-flash-lite)**. O usuário pode formular perguntas em linguagem natural e avaliar cenários alternativos de reposição sem modificar manualmente o código analítico.

[Explore o notebook do agente de IA](notebooks/supply_chain_ai_agent.ipynb).

### Arquitetura do Agente e Tool Calling

```text
Pergunta de negócio
    → LLM (Gemini API + LangChain)
    → Roteamento condicional (LangGraph)
        → Ferramentas analíticas (Python)
        → Retorno dos resultados estruturados ao LLM
        → Repetição se outras ferramentas forem necessárias
    → Resposta fundamentada nos dados

LangSmith: rastreamento das execuções e análise de latência
```

O LangGraph gerencia o estado das mensagens, os nós e o roteamento condicional. O LLM seleciona as ferramentas e seus parâmetros, enquanto os cálculos numéricos permanecem no Python.

| Ferramenta analítica | Funcionalidade |
|---|---|
| `get_demand_forecast` | Consultar previsões por produto e alocações regionais de demanda |
| `get_inventory_status` | Calcular faltas e excedentes de estoque simulados |
| `optimize_replenishment` | Reexecutar o modelo PuLP sob diferentes hipóteses de demanda |
| `assess_inventory_risk` | Reotimizar a reposição e simular incertezas com Monte Carlo |

### Análise Dinâmica de Cenários (What-if Analysis)

Um aumento hipotético de 15% na demanda da Europa Ocidental foi avaliado mantendo constantes os estoques iniciais, os custos de compra e as rotas de transferência permitidas. Os resultados abaixo abrangem **as quatro regiões do planejamento**, e não apenas a Europa Ocidental.

| Indicador | Cenário base | Europa Ocidental +15% |
|---|---:|---:|
| Demanda (unidades) | 818 | 858 |
| Transferências (unidades) | 120 | 120 |
| Compras (unidades) | 65 | 105 |
| Custo de reposição apenas por compras | US$ 6.538,60 | US$ 7.954,30 |
| Custo otimizado de reposição | US$ 3.253,50 | US$ 4.669,20 |
| Economia potencial frente a apenas compras | 50,24% | 41,30% |
| Simulações com falta de estoque | 91,3% | 91,3% |
| Falta média (unidades) | 27,35 | 28,70 |
| Custo emergencial médio | US$ 1.252,91 | US$ 1.315,90 |
| Exposição média ao custo total | US$ 4.506,41 | US$ 5.985,10 |

O custo otimizado aumentou **43,51%**, enquanto a economia potencial permaneceu em US$ 3.285,10. Como as transferências disponíveis já eram totalmente utilizadas no cenário base, as 40 unidades adicionais exigiram novas compras. A frequência de faltas nas simulações permaneceu constante, mas a severidade aumentou.

### Avaliação do Agente (Agent Evaluation)

Cinco testes independentes abrangeram consulta de previsões, diagnóstico de estoques, otimização dinâmica, análise com múltiplas ferramentas e uma solicitação de dados reais de estoque fora do escopo. A avaliação automatizada comparou as chamadas e os parâmetros com referências predefinidas e verificou o tratamento esperado dos resultados ou erros.

- **5/5 testes aprovados** em cada um dos três indicadores automatizados: seleção de ferramentas, precisão dos parâmetros e tratamento da execução.
- A avaliação qualitativa assistida por IA atribuiu **4,6/5** à precisão e à fundamentação nos dados, 5,0/5 à clareza, 4,5/5 ao reconhecimento de limitações e 4,0/5 à aplicabilidade (um caso aplicável).
- No teste com múltiplas ferramentas, o agente apresentou o custo total de reposição como custo exclusivo de compras e não comunicou claramente o escopo geográfico agregado. Esses resultados distinguem a execução analítica correta da interpretação correta.

![Resultados da avaliação do agente](images/ai_agent/agent_evaluation_results.png)

*Indicadores automatizados de execução e notas qualitativas assistidas por IA. A avaliação de cinco casos é exploratória; as notas se referem às respostas preservadas, não a novas gerações.*

### Observabilidade de LLMs com LangSmith

O LangSmith registrou a execução do agente, incluindo chamadas ao LLM, parâmetros, resultados das ferramentas e latência. Em um cenário rastreado com múltiplas ferramentas, a execução total levou **16,01 segundos**. As ferramentas de otimização e risco levaram 0,06 e 0,11 segundo, respectivamente, enquanto a geração da resposta final levou 15,11 segundos.

![Rastreamento da execução no LangSmith](images/ai_agent/langsmith_execution_trace.png)

*Registro real da execução, mostrando a orquestração do agente, chamadas ao LLM, ferramentas analíticas, parâmetros e latência. Os tempos correspondem a uma única execução, não a um benchmark sistemático.*

O agente é uma POC experimental de apoio à decisão. Não acessa sistemas de estoque em tempo real nem executa transações operacionais.

---

## Panorama dos Resultados do Projeto

![Painel de Resultados do Projeto](images/project_results_dashboard.png)

*Síntese visual dos resultados analíticos originais: precisão das previsões, economia potencial de reposição, redistribuição de estoques, incerteza da demanda, concentração de receita entre clientes e perdas de rentabilidade observadas.*

---

## Recomendações de Negócio Priorizadas

**1. Testar a redistribuição regional antes de comprar mais estoque.** Combinar previsões de demanda e saldos por produto para identificar transferências operacionalmente viáveis e menos custosas do que novas compras. Validar os custos simulados antes de qualquer aplicação real.

**2. Incorporar a incerteza ao planejamento de reposição.** Avaliar políticas de estoque de segurança e planos de contingência em conjunto com a otimização baseada em previsões pontuais, especialmente quando compras emergenciais podem ser caras. Validar as previsões em um período independente.

**3. Proteger clientes de alto valor e investigar perdas de rentabilidade.** Priorizar experimentos de retenção para os segmentos *Champions* e *At-Risk High Value* e revisar produtos com prejuízos recorrentes, preços, descontos e custos antes de alterar políticas comerciais.

---

## Implementação Técnica e Entregáveis Adicionais

### Rastreamento de Experimentos com MLflow

Quatro abordagens de previsão (**Naive, MA4, SES e Selected Models**) foram registradas no MLflow, com parâmetros de avaliação e métricas MAE/WAPE. O resumo está disponível em `outputs/mlflow_forecast_results.csv`; o banco local dos experimentos também foi salvo separadamente como backup.

### POC de Otimização de Estoques

A função reutilizável em PuLP reproduz o resultado da otimização e gera seis arquivos CSV para consulta de entradas e saídas em `outputs/inventory_poc/`. Trata-se de uma **prova de conceito para apoio à decisão**, e não de um sistema de gestão de estoques em produção.

### Avaliação de Respostas de LLMs

Um experimento complementar comparou respostas do **Claude e do ChatGPT** ao mesmo pedido de recomendações de negócio. Foram utilizados cinco critérios: precisão, fundamentação nos dados, clareza, aplicabilidade e comunicação das limitações.

As notas qualitativas foram **23/25 para Claude** e **24/25 para ChatGPT**, considerando apenas essa pergunta. A avaliação não constitui um benchmark geral dos modelos nem um estudo totalmente cego.

Consulte o [Caso de Avaliação de LLMs](llm_evaluation/llm_evaluation_case.md) para acessar o prompt, as respostas originais, as notas e os comentários.

---

## Limitações

- **Estoque e custos:** Saldos de armazéns, preços de aquisição, custos de transferência e prazos são hipotéticos; a **economia de 50,2%** não representa um resultado financeiro realizado.
- **Validação das previsões:** Os modelos foram selecionados no mesmo período em que se mediu o WAPE final de **7,4%**. A demanda regional foi distribuída por participações históricas.
- **Simulação de risco:** As estimativas de Monte Carlo dependem de uma amostra limitada de erros de previsão e de premissas operacionais simplificadas.
- **Clientes e rentabilidade:** Os segmentos RFM não comprovam abandono, e os padrões de lucro não estabelecem causas ou economias recuperáveis.
- **Implementação:** A POC e os registros do MLflow demonstram organização e reprodutibilidade dos experimentos, não um pipeline implantado em produção.
- **Avaliação do agente:** Cinco casos de teste, notas qualitativas assistidas por IA e uma execução rastreada não estabelecem confiabilidade em produção. As respostas do LLM podem variar e precisam ser reavaliadas.

## Próximos Passos

- Substituir saldos simulados, custos de aquisição e rotas logísticas por dados operacionais reais.
- Validar os modelos em um período independente e avaliar previsões por produto e região.
- Comparar reposição otimizada, políticas de estoque de segurança e compras emergenciais sob cenários de risco consistentes.
- Testar iniciativas de retenção e investigar em maior detalhe os fatores associados à rentabilidade por produto.
- Ampliar a avaliação do agente e aprimorar a interpretação financeira e a validação do escopo geográfico.

---

## Estrutura do Repositório

```text
Supply_Chain_Analytics/
├── README.md
├── README_PT.md
├── notebooks/
│   ├── NOTEBOOK_ACCESS.md
│   └── supply_chain_ai_agent.ipynb
├── images/
│   ├── business_problem_overview.png
│   ├── weekly_product_demand.png
│   ├── actual_vs_forecast.png
│   ├── rfm_segments.png
│   ├── project_results_dashboard.png
│   └── ai_agent/
│       ├── agent_evaluation_results.png
│       └── langsmith_execution_trace.png
├── outputs/
│   ├── mlflow_forecast_results.csv
│   ├── inventory_poc/
│   │   ├── inventory_scenario.csv
│   │   ├── purchase_costs.csv
│   │   ├── transfer_routes.csv
│   │   ├── transfer_plan.csv
│   │   ├── purchase_plan.csv
│   │   └── cost_summary.csv
│   └── ai_agent/
│       ├── final_demand.csv
│       ├── regional_forecast.csv
│       └── relative_errors.csv
├── llm_evaluation/
│   └── llm_evaluation_case.md
├── requirements.txt
└── requirements-agent.txt
```

## Acesso e Reprodução

**Análise original:** Desenvolvida em Google Colab com a base DataCo Smart Supply Chain. O notebook completo está disponível mediante solicitação para avaliação profissional. Consulte [NOTEBOOK_ACCESS.md](notebooks/NOTEBOOK_ACCESS.md) ou entre em contato pelo [LinkedIn](https://www.linkedin.com/in/vanessadonato/). As dependências estão em `requirements.txt`, e os CSVs da POC e o resumo dos experimentos MLflow estão disponíveis como entregáveis de referência.

**Extensão do agente de IA:** Abra [supply_chain_ai_agent.ipynb](notebooks/supply_chain_ai_agent.ipynb) no Google Colab. A extensão utiliza nove CSVs analíticos exportados, distribuídos entre `outputs/inventory_poc/` e `outputs/ai_agent/`, sem necessidade de reexecutar a base original ou os modelos de previsão.

1. Utilize as dependências de `requirements-agent.txt` como referência do ambiente registrado para o agente. Instale-as em um ambiente Python compatível, se necessário.
2. Confirme que a célula de importação aponta para as duas pastas de resultados do repositório ou para suas cópias locais/no Drive.
3. Crie uma chave de API do Gemini e cadastre-a em Secrets no Colab como `GOOGLE_API_KEY`, ativando o acesso ao notebook.
4. Para observabilidade opcional, registre um agente no LangSmith (ID `supply-chain-ai-agent`, ambiente `local`, ou adapte esses valores), cadastre `LANGSMITH_API_KEY` nos Secrets e utilize o endpoint correspondente à sua conta. Pule a seção do LangSmith se não precisar do rastreamento.
5. Execute as células em ordem. O acesso às APIs, a disponibilidade dos modelos e os limites de utilização dependem da conta do usuário. Os outputs e as notas qualitativas preservados documentam os testes realizados; novas respostas exigem nova avaliação.

Nunca publique chaves de API nem as inclua diretamente no código.

---

## Conclusão

O projeto conecta previsão de demanda, otimização matemática, simulação de riscos, segmentação de clientes e análise de rentabilidade a decisões de negócio. O agente de IA amplia essa base analítica por meio da execução dinâmica de ferramentas e da análise de cenários em linguagem natural.

O rastreamento de experimentos com MLflow, os resultados analíticos reutilizáveis, a avaliação estruturada do agente e a observabilidade com LangSmith demonstram aplicações práticas de transparência e reprodutibilidade. Os resultados identificam oportunidades potenciais sob premissas explícitas, não economias operacionais realizadas ou desempenho validado em produção.
