# Diferenças entre o texto do TCC e o código da campanha

O código da tag `v1.0-campanha` é publicado exatamente como rodou em campo. Três valores diferem do texto do TCC aprovado; os valores corretos são os do código.

| Parâmetro | Texto do TCC | Código da campanha (correto) |
| --- | --- | --- |
| Potência de transmissão LoRa (nó e gateway) | 14 dBm (Tabela 3.4) | 17 dBm |
| Pinos do HX711 (DOUT e SCK) | GPIO 27 e GPIO 14 (Tabela 4.1) | GPIO 25 e GPIO 4 |
| Fator de calibração da bateria (`BAT_CAL_FACTOR`) | 1,134 (Seção 3.7.2) | 1,100 |

Os GPIO 27 e 14 são o MOSI e o RST do rádio SX1276 na placa do nó, por isso o HX711 está nos GPIO 25 e 4.

## Diferença em relação ao backend que rodou na campanha

Durante a campanha, o backend publicado não exigia autenticação nas rotas de escrita. A proteção presente em `backend/server.js` (funções `exigirAdmin` e `exigirChaveIngestao`, com as variáveis `ADMIN_TOKEN` e `INGEST_API_KEY`) foi adicionada depois da campanha, antes da publicação deste repositório. Nenhuma outra linha do backend foi alterada.
