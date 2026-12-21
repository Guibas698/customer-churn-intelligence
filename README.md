# Customer Churn Intelligence

Quais clientes de uma operadora de telecomunicações apresentam maior probabilidade de cancelamento ao fim de 12 meses, com base no comportamento dos primeiros nove? O projeto investiga a qualidade das probabilidades e a cobertura alcançada com uma capacidade limitada de atendimento.

## 02 · Exploração do treino

[![Abrir EDA no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/02_eda.ipynb) · [Ver notebook](02_eda.ipynb)

Abra apenas o notebook 02 em CPU e selecione **Executar tudo**. Autorize o Drive. A EDA confere os hashes da fonte e das três partições, recupera o treino e gera o arquivo **Meu Drive/CustomerChurnIntelligence/02_eda/v1/eda_v1.zip**. Em caso de queda, repita a execução com a mesma versão. Os blocos concluídos são recuperados. A execução da EDA está pendente.

## 01 · Resultados da auditoria

[![Abrir auditoria no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/01_data_audit.ipynb) · [Relatório](reports/data_audit_v1) · [Manifesto](reports/data_audit_v1/manifesto.json)

A base tem 3.150 linhas, 13 preditores, um alvo binário e nenhum valor ausente. O arquivo não contém um identificador de cliente. Há 300 repetições adicionais de linhas completas e 314 ao desconsiderar o alvo. Nos nove campos conservadores, são 2.785 perfis distintos e 365 repetições adicionais. O maior grupo tem 16 linhas.

Mantivemos todos os registros. No treino, oito perfis conservadores apresentam desfechos diferentes entre seus integrantes. Excluir registros apenas pela coincidência desses campos poderia eliminar informação. A divisão por grupos manteve **zero perfis compartilhados entre partições**. Isso controla a sobreposição dos perfis definidos, sem comprovar a identidade de cada cliente.

| Partição | Linhas | Proporção | Perfis |
|---|---:|---:|---:|
| Treino | 1.886 | 59,87% | 1.672 |
| Validação | 621 | 19,71% | 556 |
| Teste | 643 | 20,41% | 557 |

No treino houve **293 cancelamentos (15,54%)** e 1.593 clientes sem cancelamento. A EDA investigará seis registros com cobrança 10, fora da escala de 0 a 9 descrita na [UCI](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset). Age e Age Group têm cinco valores distintos cada. A relação entre os dois campos ainda requer verificação.

[Distribuição do alvo](reports/data_audit_v1/classes_treino.csv) · [Esquema](reports/data_audit_v1/esquema.csv) · [Integridade](reports/data_audit_v1/integridade.json) · [Partições e hashes](reports/data_audit_v1/particoes.csv)

## Protocolo de avaliação

- **Partições** — 60% treino, 20% validação e 20% teste, com semente 42. Como há perfis conservadores repetidos, usamos cinco dobras estratificadas por grupo, com proporções aproximadas. Essa escolha impede a sobreposição de perfis e pode alterar a composição das amostras.
- **Disponibilidade temporal** — Status e Customer Value ficam fora do modelo principal. A documentação não detalha a definição operacional de inatividade nem a fórmula do valor. A análise de sensibilidade no treino medirá quanto esses campos alteram o desempenho. Associação forte, por si só, não demonstra vazamento.
- **Treino** — regressão logística, Random Forest e LightGBM com cinco dobras estratificadas por perfil, transformações ajustadas em cada dobra e busca moderada por Brier médio. A referência constante usa a prevalência de treinamento.
- **Decisões** — calibração sigmoide com previsões fora da dobra. A validação orientará a escolha do modelo e dos limiares. O protocolo distinguirá corte fixo de campanhas com capacidade de 5%, 10% ou 20% dos clientes.
- **Teste reservado** — avaliação após congelar as decisões, com intervalos por bootstrap por perfil, métricas de classificação, discriminação e probabilidade, Lift e ganhos acumulados. A interpretação incluirá SHAP, coeficientes e auditoria por idade.

## Etapas

| Etapa | Pergunta | Estado |
|---|---|---|
| 01 · Auditoria | O esquema é consistente e as partições são independentes por perfil? | Concluída |
| 02 · EDA | Como utilização, reclamações e planos se associam ao churn? | Notebook publicado |
| 03 · Atributos | Quanto os atributos derivados e os campos suspeitos mudam o desempenho? | Planejada |
| 04 · Modelagem | Como os três algoritmos se comparam nas mesmas dobras? | Planejada |
| 05 · Calibração e retenção | Quais probabilidades e regras de priorização usar? | Planejada |
| 06 · Avaliação | Qual é o desempenho fora do desenvolvimento e sua incerteza? | Planejada |

## Fonte e limites

[UCI Iranian Churn](https://doi.org/10.24432/C5JW3Z), disponibilizado em 2020, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). A UCI descreve 3.150 clientes de uma operadora iraniana. O ano de depósito não identifica o período de coleta. Os atributos são agregados. Uma divisão aleatória nesta coorte não permite medir a generalização para períodos futuros.

A propensão ao cancelamento pode orientar a priorização. Para medir a retenção incremental causada por uma campanha seria necessário observar intervenções e dispor de uma comparação causal adequada.

