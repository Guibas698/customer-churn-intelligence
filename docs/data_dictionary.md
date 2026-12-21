# Dicionário de dados

[Início](../README.md) · [Documentação da UCI](https://archive.ics.uci.edu/dataset/563/iranian+churn+dataset) · [Esquema observado](../reports/data_audit_v1/esquema.csv)

Cada linha representa um registro de cliente. O CSV contém 13 atributos e um alvo. A ordem das linhas do arquivo original é usada apenas para reproduzir as partições. Os nomes foram convertidos para minúsculas com sublinhados.

| Campo | Interpretação | Uso |
|---|---|---|
| call_failure | Contagem de falhas em chamadas | Base |
| complains | 1 indica reclamação, 0 indica ausência | Base |
| subscription_length | Meses de assinatura, que podem anteceder a janela observada | Base |
| charge_amount | Categoria ordinal de cobrança, sem unidade monetária | Base |
| seconds_of_use | Duração total das chamadas em segundos | Base |
| frequency_of_use | Número de chamadas | Base |
| frequency_of_sms | Número de mensagens de texto | Base |
| distinct_called_numbers | Números distintos contatados | Base |
| tariff_plan | 1 para pré-pago e 2 para contrato, convertido em indicador de contrato | Base |
| status | 1 para ativo e 2 para inativo | Sensibilidade |
| customer_value | Valor calculado por fórmula não especificada | Sensibilidade |
| age_group | Código ordinal de faixa etária de 1 a 5 | Auditoria |
| age | Cinco valores no treino, em correspondência com as cinco faixas | Auditoria |
| churn | 1 para cancelamento e 0 para permanência ao fim do mês 12 | Alvo |

A UCI descreve categorias de cobrança de 0 a 9. O treino contém seis registros com valor 10, mantidos como código ordinal extremo. Não há confirmação de que age represente anos exatos. A [auditoria](../reports/data_audit_v1/integridade.json) não encontrou um identificador individual.

## Atributos derivados do cenário E

Apenas a regressão logística usou o conjunto ampliado após a comparação no treino. Os nove campos da base permanecem nesse cenário. As razões assumem zero quando o denominador é zero, com indicadores para distinguir ausência de uso.

| Campo | Cálculo |
|---|---|
| total_interactions | Chamadas + SMS |
| zero_calls | 1 quando não há chamadas |
| zero_sms | 1 quando não há mensagens |
| zero_interactions | 1 quando não há chamadas nem mensagens |
| avg_call_duration | Segundos de uso divididos pelo número de chamadas |
| sms_share | SMS divididos pelo total de interações |
| failure_to_call_ratio | Falhas divididas pelas chamadas registradas, razão descritiva |
| has_failure | 1 quando há alguma falha |
| complaint_and_failure | Reclamação e falha simultâneas |
| contacts_exceed_calls | 1 quando o número de contatos distintos excede o de chamadas |

O último indicador sinaliza uma possível diferença de definição entre os campos. O treino contém 73 ocorrências. Não há observações mensais individuais para estimar recência, tendências ou quedas de consumo.
