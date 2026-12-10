# Registros de calibração

## Balança (HX711 e quatro células de carga)

Calibração em dois pontos, com tara e massa padrão de 2,800 kg.

| Etapa | Valor |
| --- | --- |
| OFFSET_ZERO após a tara | 412125 |
| Leitura com a massa padrão | 343773 (delta de 68352) |
| Fator calculado | 24411,430 contagens/kg |
| Leitura bruta logo após calibrar | 2,794 kg (erro de -0,2%) |

## Tensão da bateria (divisor 200 kΩ e 100 kΩ, GPIO 34)

| Teste | Fator usado | Firmware | Multímetro | Observação |
| --- | --- | --- | --- | --- |
| 1 | 1,123 | 4,02 V | 3,90 V | leitura acima do real; novo fator calculado 1,089 |
| 2 | 1,089 | 3,775 V | 3,90 V | leitura abaixo do real |
| 3 | 1,089 | média de 3,746 V (5 leituras) | 3,90 V | fator calculado 1,134 |

O multímetro mediu a bateria em repouso e o firmware mede durante o ciclo ativo, com queda de tensão causada pela carga. A versão que rodou na campanha usa `BAT_CAL_FACTOR = 1,100`.
