# Customer Churn Intelligence

Quais clientes de uma operadora de telecomunicações apresentam maior probabilidade de cancelamento ao fim de 12 meses, com base no comportamento dos primeiros nove? O projeto investiga a qualidade das probabilidades e a cobertura alcançada com uma capacidade limitada de atendimento.

## 06 · Avaliação final no Colab

[![Abrir avaliação no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/06_final_evaluation.ipynb) · [Código](06_final_evaluation.ipynb)

Abra somente o notebook 06 em uma nova sessão CPU, selecione **Executar tudo** e autorize o Drive. O notebook confere a reprodução das decisões da validação antes de avaliar os 643 clientes do teste. A interpretação usa apenas a validação. Os exemplos individuais estão desativados por padrão. A execução final está pendente.

Em caso de queda, repita na mesma versão e ambiente. Os ajustes de verificação são refeitos. O Drive preserva a inferência, os relatórios e os blocos de 100 réplicas do bootstrap. Compartilhe apenas **Meu Drive/CustomerChurnIntelligence/06_final_evaluation/v1/final_evaluation_v1.zip**. Mantenha as previsões individuais na pasta privada.

## 05 · Qual modelo prioriza melhor os clientes em risco?

[![Abrir validação no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/05_calibration_thresholds.ipynb) · [Decisões congeladas](reports/calibration_v1/decisoes.json) · [Relatório](reports/calibration_v1)

**O LightGBM com calibração sigmoide foi selecionado pelo menor Brier na validação.** Entre os 621 clientes, 100 cancelaram (16,10%). A previsão constante baseada na prevalência do treino obteve Brier de 0,13513. A vantagem do LightGBM sobre o Random Forest foi de 0,000684. A avaliação final usará bootstrap pareado por perfil para examinar a incerteza dessa comparação.

| Modelo | Brier original | Brier sigmoide | Versão escolhida | ROC-AUC | PR-AUC | Log Loss |
|---|---:|---:|---|---:|---:|---:|
| LightGBM | 0,055799 | 0,055051 | Sigmoide | 0,9599 | 0,8583 | 0,1814 |
| Random Forest | 0,055736 | 0,056265 | Original | 0,9544 | 0,8432 | 0,2289 |
| Regressão logística | 0,077890 | 0,078458 | Original | 0,9049 | 0,7258 | 0,2573 |

A sigmoide reduziu a Log Loss do Random Forest para 0,2007, mas aumentou o Brier. Mantivemos a versão original conforme o critério definido antes do experimento. A probabilidade média do LightGBM calibrado foi 15,82%. Na faixa de maior risco, previu em média 72,99%, enquanto 68,55% cancelaram. [Faixas de calibração](reports/calibration_v1/faixas.csv) · [Curvas](reports/calibration_v1/calibracao.png) · [Tempos de ajuste](reports/calibration_v1/tempos.csv)

### Quantos cancelamentos o ranking concentra?

| Capacidade | Contatos | Cancelamentos identificados | Precisão | Cobertura | Lift |
|---|---:|---:|---:|---:|---:|
| 5% | 31 | 31 | 100,00% | 31% | 6,21× |
| 10% | 62 | 56 | 90,32% | 56% | 5,61× |
| 20% | 124 | 85 | 68,55% | 85% | 4,26× |

Com 62 contatos, o LightGBM concentrou 56 cancelamentos, frente a cerca de 10 esperados por seleção aleatória. Ao dobrar a capacidade, os 62 contatos adicionais incluíram 29 cancelamentos. Os 31 acertos em 31 no primeiro segmento são uma observação de uma amostra pequena. Nenhuma dessas contagens estima cancelamentos evitados por uma campanha.

![Ganhos acumulados e Lift das três famílias na validação](reports/calibration_v1/retencao.png)

### Limiares fixos do LightGBM

| Regra | Limiar | Alertas | Precisão | Recall | F1 | Falsos positivos | Casos perdidos |
|---|---:|---:|---:|---:|---:|---:|---:|
| Padrão | 0,5000 | 96 | 73,96% | 71% | 0,7245 | 25 | 29 |
| F1 máximo | 0,3798 | 112 | 74,11% | 83% | 0,7830 | 29 | 17 |
| Meta de 80% de recall | 0,4267 | 107 | 74,77% | 80% | 0,7729 | 27 | 20 |

Reduzir o limiar de 0,50 para o corte de F1 máximo acrescentou 16 alertas, dos quais 12 eram cancelamentos e quatro eram falsos positivos. A seleção de limiares e versões nesta amostra pode favorecer as métricas observadas. Os cortes completos seguirão fixos no teste. Para campanhas de capacidade limitada, a regra seleciona os primeiros 5%, 10% ou 20% do ranking, arredondando para baixo e desempatando com semente 42.

[Todos os cenários](reports/calibration_v1/cenarios.csv) · [Top-K das três famílias](reports/calibration_v1/top_k.csv) · [Decis de risco](reports/calibration_v1/decis.csv) · [Curvas de limiares](reports/calibration_v1/limiares.png)



## 04 · O que a otimização acrescentou?

[![Abrir modelagem no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/04_modeling.ipynb) · [Configurações selecionadas](reports/modeling_v1/selecionados.json) · [Relatório](reports/modeling_v1)

O LightGBM apresentou o menor Brier médio nas cinco dobras do treino. O Random Forest teve a maior redução absoluta com a busca, de 0,05183 para 0,04820. Os 145 ajustes em CPU somaram **35,02 segundos** de treinamento, incluindo pré-processamento e excluindo previsão e gravação. Os 15 controles reproduziram o Brier da etapa anterior em cada dobra.

| Modelo | Brier médio ± DP | ROC-AUC | PR-AUC | Log Loss | Tempo dos ajustes |
|---|---:|---:|---:|---:|---:|
| LightGBM | 0,04156 ± 0,00981 | 0,97932 | 0,91027 | 0,13471 | 2,85 s |
| Random Forest | 0,04820 ± 0,01014 | 0,97299 | 0,87450 | 0,15693 | 31,71 s |
| Regressão logística | 0,06767 ± 0,01563 | 0,93551 | 0,77665 | 0,22071 | 0,46 s |

![Erro das configurações inicial e selecionada nas cinco dobras e diferenças entre ajuste e avaliação](reports/modeling_v1/comparacao.png)

O Random Forest ajustou muito bem as linhas usadas para treinamento (Brier de 0,01156), mas apresentou o maior aumento de erro nas linhas reservadas de cada dobra (+0,03664). Essa diferença foi +0,02906 no LightGBM e +0,00320 na regressão. Uma diferença menor pode coexistir com erro maior fora do ajuste, como ocorreu na regressão. Os números justificam examinar a calibração na validação independente.

O critério foi o menor Brier médio por família entre 29 configurações, com pesos iguais para as cinco dobras por perfil. A dispersão entre dobras não é um intervalo de confiança. Como as mesmas dobras orientaram a engenharia de atributos e a otimização, essas estimativas podem ser otimistas.

[Melhores configurações](reports/modeling_v1/melhores.csv) · [Busca completa](reports/modeling_v1/resumo.csv) · [Resultados por dobra](reports/modeling_v1/dobras.csv) · [Ambiente e parâmetros](reports/modeling_v1/manifesto.json)



## 03 · O que os atributos acrescentaram?

[![Abrir atributos no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/03_feature_engineering.ipynb) · [Relatório](reports/features_v1) · [Seleção](reports/features_v1/selecao.json)

Foram 75 ajustes em CPU com parâmetros fixos, somando 12,88 segundos de treinamento. Cada cenário usou as mesmas cinco dobras estratificadas por perfil nos 1.886 clientes do treino. A tabela mostra o Brier médio com peso igual para cada dobra. Quanto menor, melhor. A referência constante baseada na prevalência de cada ajuste obteve 0,13152.

| Modelo | A · Base | B · + Status | C · + Valor | D · + Ambos | E · + Derivados | Seleção |
|---|---:|---:|---:|---:|---:|---|
| Logística | 0,068383 | 0,067760 | 0,068505 | 0,067813 | 0,068352 | E |
| Random Forest | 0,051834 | 0,045683 | 0,052884 | 0,046696 | 0,053914 | A |
| LightGBM | 0,042007 | 0,037468 | 0,043468 | 0,038120 | 0,044507 | A |

![Diferenças de Brier por família, cenário e dobra em relação à referência A](reports/features_v1/comparacao.png)

### Decisões para a otimização

- **Regressão logística** — os dez atributos derivados reduziram o erro médio em 0,000031 e melhoraram três das cinco dobras. O cenário E passou pela regra definida antes do experimento. O ganho é pequeno em relação à dispersão entre dobras e não estabelece uma vantagem consistente.
- **Random Forest e LightGBM** — os atributos derivados elevaram o erro médio em 0,002081 e 0,002501, respectivamente. Mantivemos os nove campos originais do cenário A para ambos.
- **Status** — sua inclusão isolada reduziu o Brier em cinco dobras no Random Forest, quatro no LightGBM e três na regressão. O efeito mostra a utilidade preditiva do campo, mas não esclarece quando o estado de inatividade foi registrado.
- **Customer Value** — sua inclusão isolada aumentou o erro médio nas três famílias. A fórmula permanece incerta. Os cenários B, C e D ficam restritos à investigação de vazamento.

O LightGBM de referência alcançou ROC-AUC média de 0,9801 e PR-AUC de 0,9060 sem os campos suspeitos. As dobras tiveram de 44 a 75 cancelamentos. A separação por perfis protege contra coincidências exatas nos nove campos, mas não garante que os clientes sejam independentes nem simula uma coorte futura. Os resultados de desenvolvimento ainda precisam de confirmação fora do treino.

[Resumo dos cenários](reports/features_v1/resumo.csv) · [Resultados por dobra](reports/features_v1/dobras.csv) · [Partições](reports/features_v1/particoes_cv.csv) · [Ambiente e parâmetros](reports/features_v1/manifesto.json)



## 02 · O que distingue os clientes que cancelaram?

[![Abrir EDA no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/02_eda.ipynb) · [Tabelas e gráficos](reports/eda_v1) · [Manifesto do Colab](reports/eda_v1/manifesto.json)

**Reclamações concentram risco, mas têm cobertura limitada.** Entre os clientes com reclamação, 122 de 145 cancelaram. Uma estratégia restrita a esse grupo deixaria de fora 171 dos 293 cancelamentos do treino (58,36%). Esse resultado descreve a amostra e não estima quantos clientes uma intervenção conseguiria reter.

| Segmento | Clientes | Cancelamentos | Taxa | IC de 95% por perfil |
|---|---:|---:|---:|---:|
| Com reclamação | 145 | 122 | 84,14% | 78,01% a 90,13% |
| Sem reclamação | 1.741 | 171 | 9,82% | 7,95% a 11,69% |
| Ativos | 1.404 | 64 | 4,56% | 3,50% a 5,62% |
| Inativos | 482 | 229 | 47,51% | 42,00% a 52,54% |

As duas comparações usam os mesmos clientes sob critérios diferentes. Os intervalos da tabela vêm de mil reamostragens por perfil dentro de cada segmento. O gráfico mostra intervalos de Wilson por linha. [Reclamações](reports/eda_v1/02_comportamento/reclamacao.csv) · [Status](reports/eda_v1/03_sensibilidade/status.csv)

![Taxas de cancelamento no treino por reclamações, plano, assinatura, chamadas, SMS e falhas](reports/eda_v1/02_comportamento/comportamento.png)

### Implicações para os atributos

- **Status.** Entre 482 inativos, 253 não cancelaram. Outros 64 clientes ativos cancelaram. O estado de atividade não reproduz diretamente o alvo. Ainda falta confirmar o critério de inatividade e o momento da medição. [Contagens](reports/eda_v1/03_sensibilidade/status_churn.csv)
- **Customer Value.** O valor calculado tem correlação de Spearman de 0,773 com SMS e 0,707 com duração de uso. Em cinco dos 104 perfis conservadores repetidos, o valor varia entre clientes. Sem a fórmula, a origem de toda a informação permanece incerta. [Correlações](reports/eda_v1/04_correlacoes/spearman.png) · [Redundância](reports/eda_v1/04_correlacoes/redundancia.csv)
- **Uso.** Dos 75 clientes sem chamadas, 44 cancelaram. Há somente 28 perfis nesse grupo. Em 73 linhas, os contatos distintos excedem as chamadas. Por isso, incluímos indicadores de ausência de uso e de inconsistência, evitando interpretar contatos por chamada como diversidade. [Chamadas](reports/eda_v1/02_comportamento/chamadas.csv) · [Coerência](reports/eda_v1/01_distribuicoes/coerencia.csv)
- **Cobrança e idade.** Os seis registros com cobrança 10 serão preservados como categoria ordinal extrema. A idade assume cinco valores em correspondência exata com as cinco faixas no treino. Reservamos ambos os campos para auditoria. [Cobrança](reports/eda_v1/03_sensibilidade/cobranca.csv) · [Idade e faixa](reports/eda_v1/03_sensibilidade/idade_faixa.csv)
- **Plano.** Houve apenas quatro cancelamentos em 140 contratos. A estimativa de 2,86% exige cautela ao comparar com 16,55% no pré-pago. [Planos](reports/eda_v1/02_comportamento/plano.csv)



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
| 02 · EDA | Como utilização, reclamações e planos se associam ao churn? | Concluída |
| 03 · Atributos | Quanto os atributos derivados e os campos suspeitos mudam o desempenho? | Concluída |
| 04 · Modelagem | Como os três algoritmos se comparam nas mesmas dobras? | Concluída |
| 05 · Calibração e retenção | Quais probabilidades e regras de priorização usar? | Concluída |
| 06 · Avaliação | Qual é o desempenho fora do desenvolvimento e sua incerteza? | Notebook publicado |

## Fonte e limites

[UCI Iranian Churn](https://doi.org/10.24432/C5JW3Z), disponibilizado em 2020, [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). A UCI descreve 3.150 clientes de uma operadora iraniana. O ano de depósito não identifica o período de coleta. Os atributos são agregados. Uma divisão aleatória nesta coorte não permite medir a generalização para períodos futuros.

A propensão ao cancelamento pode orientar a priorização. Para medir a retenção incremental causada por uma campanha seria necessário observar intervenções e dispor de uma comparação causal adequada.

