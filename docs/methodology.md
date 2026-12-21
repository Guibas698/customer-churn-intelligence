# Método e reprodução

[Início](../README.md) · [Experimentos](../EXPERIMENTS.md) · [Campos](data_dictionary.md)

## Fonte, unidade e tempo

O escore estima a probabilidade de churn ao fim do mês 12 com atributos agregados dos primeiros nove meses. O intervalo de três meses descreve o horizonte entre a janela de observação e o desfecho. Não conhecemos a data individual de cada cancelamento. Os resultados se aplicam à amostra histórica de uma operadora iraniana.

A [auditoria](../reports/data_audit_v1/manifesto.json) fixa o SHA-256 do CSV. Todos os 3.150 registros foram mantidos com peso igual por linha. Cada combinação exata dos nove campos conservadores recebeu um grupo. O agrupamento exclui o alvo, os campos demográficos, Status e Customer Value. Existem 2.785 perfis, com até 16 registros por perfil. As métricas por linha podem dar mais influência a padrões repetidos.

## Separação e modelagem

1. A etapa 01 verificou a estrutura da fonte e usou StratifiedGroupKFold com cinco blocos, embaralhamento e semente 42. O primeiro bloco foi reservado para teste, o segundo para validação e os três restantes para treino. A posição inicial é zero. As posições ordenadas foram convertidas em inteiros de 64 bits little-endian e registradas por [hash](../reports/data_audit_v1/particoes.csv).
2. A EDA e a investigação dos atributos usaram apenas o treino. Dentro dele, cinco dobras estratificadas por perfil foram mantidas iguais em todas as comparações. A regra para aceitar os dez atributos derivados exigiu menor Brier médio e melhora em pelo menos três dobras. As variáveis de disponibilidade incerta foram restritas à análise de sensibilidade.
3. Cada pipeline fez transformações por linha e, no modelo linear, padronização ajustada dentro da dobra. A distribuição original das classes foi preservada. Foram comparadas 29 configurações. O menor Brier médio, com peso igual por dobra e desempate pelo menor índice, definiu os parâmetros de cada família.
4. A etapa 05 ajustou uma sigmoide logística sem penalização sobre o logit das probabilidades fora da dobra do treino, limitadas ao intervalo de 10⁻⁷ a 1 − 10⁻⁷ para essa transformação. Como as dobras orientaram a busca, esses escores serviram para ajustar o calibrador. A avaliação das versões ocorreu nos 621 registros de validação. Em empate, prevaleceu a versão original.
5. A validação determinou a ordem pelo Brier e três cortes por família. O alerta ocorre quando p ≥ corte. Para F1 máximo e recall de pelo menos 80%, escolhemos o maior corte elegível. A referência é 0,50. A versão selecionada e os valores completos estão no [JSON de decisões](../reports/calibration_v1/decisoes.json).
6. A etapa 06 reajustou cada pipeline no treino original, recuperou os calibradores e conferiu as previsões de validação a oito casas decimais. Os três modelos passaram por hash. Os parâmetros foram mantidos no teste. Para interpretar os modelos, a análise usou os 621 registros da validação. LightGBM usou contribuições nativas de árvore e Random Forest usou TreeExplainer para a classe positiva.

## Métricas e incerteza

- O **Brier** é a média de (p − y)². O Brier Skill Score é 1 − Brier do modelo / Brier da prevalência constante de treinamento. A Log Loss complementa a análise de probabilidades extremas.
- A **ROC-AUC** mede discriminação. A **PR-AUC** usa integração trapezoidal da curva precisão–recall. A calibração compara médias previstas e observadas em faixas por quantis, preservando empates.
- No **Top-K**, K é a parte inteira de n multiplicado por 5%, 10% ou 20%. A ordenação usa probabilidade decrescente arredondada a 12 casas. O desempate usa uma permutação NumPy com semente 42 independente do alvo. Precisão é a proporção de cancelamentos na lista. Recall é a fração de todos os cancelamentos coberta pela lista. Lift é a precisão dividida pela prevalência do conjunto avaliado.
- O **bootstrap pareado** reamostrou 557 perfis com reposição por réplica, incluindo todas as linhas dos perfis sorteados. Cada modelo recebeu a mesma amostra. O tamanho em linhas e o número de contatos do Top 10% puderam variar. Foram 20 lotes de 100 réplicas, com sementes derivadas de 42 e do índice do lote. As 2.000 réplicas foram válidas. Os limites são os percentis 2,5 e 97,5. A diferença de Brier compara as duas primeiras famílias da validação, na ordem definida previamente.
- A auditoria aplica os mesmos cortes a todos os segmentos e omite grupos com menos de 30 registros. A coluna fragil marca menos de dez eventos ou não eventos. Consulte também o número de perfis distintos, que pode ser bem menor que o número de clientes.

## Executar no Colab

Use os links do [README](../README.md) com uma sessão de CPU e autorize o Drive. Cada etapa contém as decisões necessárias para sua execução e registra versões. Os notebooks 02 a 06 verificam as posições da auditoria ou tentam reconstruí-las se os índices privados estiverem ausentes. Diferenças entre versões do Scikit-learn podem alterar a divisão. Se houver bloqueio, compare o ambiente com o [manifesto final](../reports/final_evaluation_v1/manifesto.json) e restaure os índices da etapa 01.

A pasta Meu Drive/CustomerChurnIntelligence separa as etapas por versão. Execute tudo novamente para recuperar checkpoints íntegros. No notebook 06, os ajustes de validação são refeitos, a inferência de teste pode ser recuperada e o bootstrap é retomado por lote. Não publique os arquivos privados. Alterações no código pedem nova versão e devem ser tratadas como experimentos posteriores ao teste.

Os arquivos em reports preservam as saídas do Colab. O manifesto de cada pasta registra os hashes dos arquivos gerados. As dependências diretas do ambiente observado estão em [requirements.txt](../requirements.txt). A integração com Drive e o download automático dependem do Colab.
