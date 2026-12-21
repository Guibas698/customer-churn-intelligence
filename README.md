# Customer Churn Intelligence

**Se uma equipe pudesse contatar apenas 10% da carteira, quantos cancelamentos estariam nessa lista?**

No teste com 643 clientes de uma operadora iraniana, o LightGBM concentrou **59 dos 102 cancelamentos nos primeiros 64 contatos**. Uma lista aleatória do mesmo tamanho incluiria, em média, 10,15 casos. O ganho de concentração foi de **5,81×**. O estudo estima risco de cancelamento. Para saber quantos clientes aceitariam uma oferta e permaneceriam, seria necessário testar uma intervenção.

[![Abrir avaliação no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/06_final_evaluation.ipynb) · [Resultados em CSV](reports/final_evaluation_v1/teste.csv) · [Experimentos](EXPERIMENTS.md) · [Metodologia](docs/methodology.md) · [Dicionário](docs/data_dictionary.md)

## Como a capacidade de atendimento muda a cobertura

Os clientes foram ordenados pela probabilidade estimada de churn. Cada linha representa uma campanha simulada com um limite de contatos definido antes do teste. A cobertura indica a fração dos 102 cancelamentos incluída na lista.

| Capacidade | Contatos | Cancelamentos na lista | Precisão | Cobertura | Lift |
|---|---:|---:|---:|---:|---:|
| 5% | 32 | 32 | 100,00% | 31,37% | 6,30× |
| 10% | 64 | 59 | 92,19% | 57,84% | 5,81× |
| 20% | 128 | 93 | 72,66% | 91,18% | 4,58× |

Dobrar a capacidade de 64 para 128 acrescentaria 34 casos de churn entre os 64 contatos adicionais. A precisão desse segundo grupo seria de 53,13%. O resultado perfeito nos primeiros 32 contatos vem de uma amostra pequena. Para o Lift@10%, o intervalo de confiança de 95% foi de 4,71× a 6,99×.

![Cobertura e concentração de cancelamentos por fração da carteira priorizada no teste](reports/final_evaluation_v1/retencao.png)

[Comparação das campanhas](reports/final_evaluation_v1/top_k.csv) · [Resultados por decil](reports/final_evaluation_v1/decis.csv) · [Ganhos acumulados](reports/final_evaluation_v1/ganhos.csv)

## Desempenho no teste reservado

O **LightGBM com calibração sigmoide** foi escolhido pelo menor Brier na validação. Antes de abrir o teste, os três pipelines reproduziram por hash as probabilidades originais da validação. Cada modelo conserva seu próprio limiar de F1 máximo definido nessa etapa.

| Modelo | Brier ↓ | ROC-AUC | PR-AUC | Log Loss ↓ | Precisão | Recall | F1 |
|---|---:|---:|---:|---:|---:|---:|---:|
| LightGBM | **0,04465** | **0,9753** | **0,8906** | **0,1394** | **74,17%** | 87,25% | **0,8018** |
| Random Forest | 0,05148 | 0,9645 | 0,8464 | 0,1639 | 68,35% | **93,14%** | 0,7884 |
| Regressão logística | 0,07446 | 0,9193 | 0,7210 | 0,2413 | 66,00% | 64,71% | 0,6535 |

A referência constante usou a prevalência do treino e obteve Brier de 0,13348. O LightGBM reduziu esse erro quadrático em **66,55%**. Sua probabilidade média foi 16,26% para uma frequência observada de 15,86%. No quinto de maior risco, a previsão média foi 73,64% e a frequência observada foi 72,87%.

**Incerteza.** A diferença de Brier entre LightGBM e Random Forest foi −0,00683, com IC de 95% de −0,01167 a −0,00212. O intervalo favorece o LightGBM nesta amostra. As 2.000 réplicas pareadas reamostraram os 557 perfis do teste, mantendo os modelos fixos. O procedimento não mede variação entre treinamentos ou períodos futuros.

![Curvas ROC, precisão e recall e calibração dos três modelos no teste](reports/final_evaluation_v1/curvas.png)

[Intervalos de confiança](reports/final_evaluation_v1/bootstrap.csv) · [Faixas de calibração](reports/final_evaluation_v1/faixas.csv) · [Tempos de ajuste e verificações](reports/final_evaluation_v1/ajustes.csv)

## O que muda com um limiar fixo?

O limiar de probabilidade permite que o volume de alertas varie. A política de capacidade fixa, por sua vez, limita o número de contatos. A tabela mostra os cortes do LightGBM definidos na validação e aplicados sem alterações.

| Regra da validação | Corte | Alertas | Acertos de churn | Falsos positivos | Casos perdidos |
|---|---:|---:|---:|---:|---:|
| Padrão | 0,5000 | 111 | 85 | 26 | 17 |
| Meta de 80% de recall | 0,4267 | 117 | 87 | 30 | 15 |
| F1 máximo | 0,3798 | 120 | 89 | 31 | 13 |

Reduzir o corte de 0,50 para 0,3798 acrescentou nove alertas, quatro deles de clientes que cancelaram. No próprio corte de F1, o Random Forest identificou seis casos a mais que o LightGBM e gerou 13 falsos positivos adicionais. O custo de contato e o efeito de uma oferta seriam necessários para escolher uma política econômica.

[Todos os limiares](reports/final_evaluation_v1/cenarios.csv) · [Matrizes de confusão](reports/final_evaluation_v1/matrizes.png)

## Onde o modelo errou

**21 dos 31 falsos positivos** do LightGBM vieram de clientes sem chamadas nem SMS. Nesse segmento, 22 dos 46 clientes cancelaram. O risco médio previsto foi 62,75%, contra 47,83% observado. O segmento reúne apenas oito perfis distintos. Antes de propor uma ação de retenção, vale verificar em outra coorte se ausência de uso representa desengajamento ou uma limitação da medição.

Idade e faixa etária ficaram fora dos preditores. Nos grupos com pelo menos 30 clientes, o mesmo limiar de 0,3798 produziu os seguintes resultados.

| Faixa da UCI | Clientes | Cancelamentos | Recall | Taxa de falsos positivos | Erro médio de calibração |
|---|---:|---:|---:|---:|---:|
| 2 | 236 | 38 | 94,74% | 8,59% | +2,42 p.p. |
| 3 | 281 | 51 | 86,27% | 3,48% | −1,29 p.p. |
| 4 | 77 | 13 | 69,23% | 1,56% | −4,16 p.p. |

Erro médio positivo indica superestimação. A faixa 4 teve apenas 13 eventos. Essas diferenças merecem acompanhamento e não estabelecem discriminação nem comprovam equidade. [Auditoria por grupo e segmento](reports/final_evaluation_v1/grupos.csv)

## O que influenciou as previsões

Na validação, a duração total das chamadas, a categoria de cobrança e a frequência de chamadas lideraram a importância média absoluta de SHAP do LightGBM. Reclamações lideraram no Random Forest e tiveram o maior coeficiente em módulo na regressão padronizada (+0,915). Atribuições podem se dividir entre variáveis correlacionadas.

![Contribuições SHAP do LightGBM na margem anterior à calibração, calculadas na validação](reports/final_evaluation_v1/LightGBM_shap.png)

Cada ponto representa uma contribuição na margem do LightGBM antes da calibração. Valores positivos elevam a margem. As contribuições do Random Forest estão na escala de probabilidade. As magnitudes entre modelos não são diretamente comparáveis.

[Dependências do LightGBM](reports/final_evaluation_v1/LightGBM_dependencia.png) · [SHAP do Random Forest](reports/final_evaluation_v1/RandomForest_shap.png) · [Coeficientes da regressão](reports/final_evaluation_v1/coeficientes.csv)

## Dados e desenho do estudo

A [UCI Iranian Churn](https://doi.org/10.24432/C5JW3Z) reúne 3.150 registros de uma operadora iraniana. Os atributos agregam nove meses e o desfecho indica o estado ao fim do mês 12. A UCI publicou a base em 2020. O ano da coleta não está estabelecido na documentação consultada.

- **Divisão por perfil.** Treino com 1.886 registros, validação com 621 e teste com 643. Nenhum perfil definido pelos nove campos conservadores atravessa as partições.
- **Investigação de vazamento.** Status melhorou o Brier médio das três famílias, mas a definição operacional de inatividade permanece incerta. Customer Value não tem fórmula documentada na fonte. Ambos ficaram restritos aos experimentos de sensibilidade.
- **Seleção.** Cinco dobras por perfil, 75 ajustes de sensibilidade e 145 de otimização. Os ajustes da busca em CPU somaram 35,02 s. A calibração usou previsões fora da dobra no treino. A validação definiu o modelo, as versões e os cortes. [Decisões congeladas](reports/calibration_v1/decisoes.json)

### Limites e próximo experimento

A divisão aleatória de uma única coorte não testa mudança temporal nem generalização para outra operadora. Sem identificador confiável, agrupar perfis iguais não garante independência entre clientes. O próximo experimento sugerido é validar em outra coorte e, dentro de faixas de risco, sortear clientes entre atendimento habitual e uma intervenção definida. A diferença de cancelamento entre grupos permitiria estimar retenção incremental. O conjunto atual não contém essa comparação.

## Reproduzir no Google Colab

Para reproduzir o relatório, abra o **06** em uma nova sessão CPU e selecione **Executar tudo**. Os notebooks recuperam as decisões anteriores sem exigir execução sequencial. Autorize o Drive para os checkpoints. Mantenha privados os arquivos individuais e deixe os exemplos locais de SHAP desativados ao compartilhar o notebook.

| Etapa | Código | Executar | Resultados |
|---|---|---|---|
| 01 | [Auditoria](01_data_audit.ipynb) | [![Abrir Auditoria no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/01_data_audit.ipynb) | [Relatório](reports/data_audit_v1) |
| 02 | [Exploração](02_eda.ipynb) | [![Abrir Exploração no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/02_eda.ipynb) | [Relatório](reports/eda_v1) |
| 03 | [Atributos e vazamento](03_feature_engineering.ipynb) | [![Abrir Atributos e vazamento no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/03_feature_engineering.ipynb) | [Relatório](reports/features_v1) |
| 04 | [Otimização](04_modeling.ipynb) | [![Abrir Otimização no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/04_modeling.ipynb) | [Relatório](reports/modeling_v1) |
| 05 | [Calibração e retenção](05_calibration_thresholds.ipynb) | [![Abrir Calibração e retenção no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/05_calibration_thresholds.ipynb) | [Relatório](reports/calibration_v1) |
| 06 | [Avaliação final](06_final_evaluation.ipynb) | [![Abrir Avaliação final no Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/Guibas698/customer-churn-intelligence/blob/main/06_final_evaluation.ipynb) | [Relatório](reports/final_evaluation_v1) |

[Dependências](requirements.txt) · [Ambiente e hashes do teste](reports/final_evaluation_v1/manifesto.json) · [Método e reprodução](docs/methodology.md) · [Histórico dos experimentos](EXPERIMENTS.md)

**Atribuição.** Iranian Churn, UCI Machine Learning Repository, 2020. [Licença CC BY 4.0](https://creativecommons.org/licenses/by/4.0/). O projeto padronizou campos, derivou atributos e produziu análises, tabelas e visualizações.
