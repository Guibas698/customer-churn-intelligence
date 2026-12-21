# Customer Churn Intelligence

Quais clientes de uma operadora de telecomunicações apresentam maior probabilidade de cancelamento ao fim de 12 meses, com base no comportamento dos primeiros nove? O projeto investiga a qualidade das probabilidades e a cobertura alcançada com uma capacidade limitada de atendimento.

## 01 · Auditoria e separação dos dados

[![Abrir no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/01_data_audit.ipynb) · [Ver notebook](01_data_audit.ipynb)

**Primeira execução pendente.** Os números da descrição da base vêm da documentação da UCI. Os resultados da auditoria serão registrados após a execução no Colab.

1. Abra o notebook em uma sessão CPU e selecione **Executar tudo**.
2. Autorize a montagem do Drive. O notebook baixa o CSV, registra seu SHA-256 e confere o esquema.
3. Em caso de interrupção, execute tudo novamente com a mesma versão. Os dados e os índices salvos ficam na pasta privada do projeto no Drive.
4. Guarde o arquivo **data_audit_v1.zip**. A cópia no Drive fica em **Meu Drive/CustomerChurnIntelligence/01_data_audit/v1**. O pacote inclui esquema, partições, classes do treino, integridade e manifesto. Os dados individuais e índices ficam fora da exportação.

## Protocolo de avaliação

- **Partições** — 60% treino, 20% validação e 20% teste, com semente 42. Se houver perfis conservadores repetidos, usaremos cinco dobras estratificadas por grupo, com proporções aproximadas. Essa escolha impede a sobreposição de perfis e pode alterar a composição das amostras.
- **Disponibilidade temporal** — Status e Customer Value ficam fora do modelo principal. A documentação não detalha a definição operacional de inatividade nem a fórmula do valor. A análise de sensibilidade no treino medirá quanto esses campos alteram o desempenho. Associação forte, por si só, não demonstra vazamento.
- **Treino** — regressão logística, Random Forest e LightGBM com cinco dobras, transformações ajustadas em cada dobra e busca moderada por Brier médio. A referência constante usa a prevalência de treinamento.
- **Decisões** — calibração sigmoide com previsões fora da dobra. A validação orientará a escolha do modelo e dos limiares. O protocolo distinguirá corte fixo de campanhas com capacidade de 5%, 10% ou 20% dos clientes.
- **Teste reservado** — avaliação após congelar as decisões, com intervalos por bootstrap, métricas de classificação, discriminação e probabilidade, Lift e ganhos acumulados. A interpretação incluirá SHAP, coeficientes e auditoria por idade.

## Etapas

| Etapa | Pergunta | Estado |
|---|---|---|
| 01 · Auditoria | O esquema é consistente e as partições são independentes por perfil? | Notebook publicado |
| 02 · EDA | Como utilização, reclamações e planos se associam ao churn? | Planejada |
| 03 · Atributos | Quanto os atributos derivados e os campos suspeitos mudam o desempenho? | Planejada |
| 04 · Modelagem | Como os três algoritmos se comparam nas mesmas dobras? | Planejada |
| 05 · Calibração e retenção | Quais probabilidades e regras de priorização usar? | Planejada |
| 06 · Avaliação | Qual é o desempenho fora do desenvolvimento e sua incerteza? | Planejada |

## Fonte e limites

[UCI Iranian Churn](https://doi.org/10.24432/C5JW3Z), disponibilizado em 2020, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). A UCI descreve 3.150 clientes de uma operadora iraniana. O ano de depósito não identifica o período de coleta. Os atributos são agregados. Uma divisão aleatória nesta coorte não permite medir a generalização para períodos futuros.

A propensão ao cancelamento pode orientar a priorização. Para medir a retenção incremental causada por uma campanha seria necessário observar intervenções e dispor de uma comparação causal adequada.

