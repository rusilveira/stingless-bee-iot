# Dados da campanha experimental

`campanha_2026-05-30_a_2026-06-06.csv` tem as 592 leituras brutas da campanha, exportadas do banco PostgreSQL em 09/12/2026, sem nenhum filtro.

| Coluna | Significado |
| --- | --- |
| id | identificador da leitura no banco |
| colmeia_id | identificador do nó (`jatai_01`) |
| temperatura, umidade | campos legados, repetem os valores internos |
| temperatura_interna, umidade_interna | DHT22 interno (°C, %UR) |
| temperatura_externa, umidade_externa | DHT22 externo (°C, %UR) |
| peso | massa da colmeia (kg) |
| bateria | tensão da bateria (V) |
| datacompleta_utc | instante de chegada ao backend, em UTC |

Observações:

- Os dias da campanha (30/05 a 06/06) são dias em UTC. Em horário de Brasília (UTC-3), a primeira leitura é de 29/05 às 21:10.
- O timestamp é o de chegada ao backend, não o de aquisição no nó.
- Os dados são brutos: incluem as leituras descartadas no TCC (por exemplo, peso de cerca de 16,8 kg e tensões de bateria abaixo de 3,3 V).
