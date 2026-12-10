# Sistema embarcado de monitoramento remoto para meliponicultura

*English summary:* low-cost ESP32 + LoRa system for remote monitoring of stingless bee (*Tetragonisca angustula*) hives, field-tested for eight days on a real colony in southern Brazil.

Sistema IoT de baixo custo para monitorar peso, temperatura e umidade (interna e externa) e tensão da bateria de colmeias de meliponíneos. Foi desenvolvido no Trabalho de Conclusão de Curso de Engenharia Elétrica de Ruan da Silva Silveira na UNIPLAC (Lages, SC), aprovado em 25/06/2026, com orientação do Prof. Thiago Spindola Coelho e coorientação do Prof. Juliano Machado Menegazzo.

> **Diferenças em relação ao texto do TCC:** o código deste repositório é publicado exatamente como rodou em campo. Três valores diferem do texto aprovado e estão documentados em [docs/diferencas-texto-codigo.md](docs/diferencas-texto-codigo.md). Os demais registros técnicos (calibração e validação do enlace LoRa) estão na pasta [docs](docs).

## Arquitetura

```
Nó sensor (ESP32 + SX1276)  --LoRa 915 MHz-->  Gateway (ESP32)  --HTTPS-->  Backend (Node.js + PostgreSQL)  -->  Dashboard (React)
 HX711 + 4 células de carga                     valida CRC16,                API REST                          gráficos e alertas
 2x DHT22, divisor de bateria                   envia ACK, deduplica
 deep sleep, painel solar
```

## Hardware

| Bloco | Componentes |
| --- | --- |
| Nó sensor | ESP32 DevKit (`esp32dev`), rádio LoRa SX1276, display OLED SSD1306 |
| Pesagem | Conversor HX711 e quatro células de carga |
| Ambiente | Dois sensores DHT22 (interno e externo) |
| Alimentação | Duas células Li-Ion 18650 em paralelo, painel solar de 6 V / 7 W, carregador CN3065, regulador AMS1117-3,3 |
| Medição da bateria | Divisor resistivo de 200 kΩ e 100 kΩ no GPIO 34 |
| Gateway | ESP32 DevKit (`esp32dev`) com rádio LoRa SX1276 e Wi-Fi |

## Estrutura do repositório

| Pasta | Conteúdo |
| --- | --- |
| `firmware/sensor-node` | Firmware do nó sensor (PlatformIO, Arduino) |
| `firmware/gateway` | Firmware do gateway LoRa para Wi-Fi |
| `firmware/lora-link-validation` | Firmwares usados para validar o enlace LoRa confiável (ACK, CRC16, sequência) |
| `backend` | API REST em Node.js, Express e PostgreSQL |
| `dashboard` | Dashboard web em React (Vite) |
| `docs` | Diferenças entre texto e código, calibração, testes de enlace |
| `data` | Dados da campanha experimental |

## Versão da campanha experimental

A tag `v1.0-campanha` corresponde exatamente ao código que rodou na campanha de campo de 30/05 a 06/06/2026, numa colmeia de *Tetragonisca angustula* (Jataí) no Meliponário Seifert, em Correia Pinto (SC).

| Parâmetro | Valor |
| --- | --- |
| Rádio | LoRa ponto a ponto, 915 MHz, SF9, 250 kHz, CR 4/5, 17 dBm, preâmbulo de 12 símbolos |
| Ciclo do nó | 15 min de deep sleep e cerca de 65 s ativo |
| Payload | 16 bytes, inteiros escalados, CRC16-CCITT, ACK com eco de sequência, até 3 tentativas |
| Peso | média aparada de 25 amostras, calibração em dois pontos e filtro EWMA adaptativo (α = 0,35 ou 0,12) |
| Alimentação | 2 células Li-Ion 18650 em paralelo, painel de 6 V / 7 W, CN3065, AMS1117-3,3 |

## Resultados da campanha

Campanha de 8 dias (30/05 a 06/06/2026), com 592 registros brutos e intervalo mediano de 16 minutos entre leituras. Após o refinamento descrito no TCC:

| Variável | Válidas / brutas | Resultado |
| --- | --- | --- |
| Temperatura e umidade internas | 591 / 592 | média de 15,26 °C (12,3 a 17,79 °C) e 89,94 %UR |
| Temperatura e umidade externas | 569 / 592 | média de 13,80 °C e 83,72 %UR |
| Peso da colmeia | 338 / 592 | média de 6,579 kg, amplitude de 0,500 kg |
| Tensão da bateria | 543 / 592 | média diária caiu de 4,084 V para 3,789 V; mínima de 3,744 V |

O interior da colmeia ficou, em média, 1,43 °C mais quente e 6,2 pontos percentuais mais úmido que o ambiente externo. As principais limitações foram a convergência do filtro EWMA após instabilidades de alimentação (42,9% das leituras de peso descartadas), mau contato no DHT22 externo, o posicionamento periférico do sensor interno e a autonomia insuficiente do sistema solar em dias nublados. Os dados brutos estão em [data](data) e a análise completa está no capítulo 5 do TCC.

## Como compilar e rodar

### Firmware do nó sensor e do gateway

1. Instale o [PlatformIO](https://platformio.org/) (extensão do VS Code).
2. Abra a pasta `firmware/sensor-node` ou `firmware/gateway`. As bibliotecas listadas no `platformio.ini` são baixadas automaticamente.
3. No gateway, preencha `include/config.h` com o nome e a senha da sua rede Wi-Fi e com o endereço do seu backend (`https://seu-backend/api/readings`).
4. Conecte o ESP32 por USB e use **Upload**. O monitor serial usa 115200 baud.

Depois de preencher o `config.h` com dados reais, não faça commit desse arquivo.

### Firmwares de validação do enlace LoRa

`firmware/lora-link-validation/tx-node` e `firmware/lora-link-validation/rx-gateway` são projetos PlatformIO independentes, usados na fase de bancada. Grave um em cada placa e acompanhe os dois monitores seriais. O relatório está em [docs/validacao-enlace-lora.md](docs/validacao-enlace-lora.md).

### Backend

Requer Node.js 20 e um banco PostgreSQL. As variáveis de ambiente estão descritas em [backend/.env.example](backend/.env.example).

Linux, macOS ou Git Bash:

```bash
cd backend
npm install
DATABASE_URL=postgresql://... ADMIN_TOKEN=... npm start
```

Windows (PowerShell):

```powershell
cd backend
npm install
$env:DATABASE_URL = "postgresql://..."
$env:ADMIN_TOKEN = "..."
npm start
```

A API sobe em `http://localhost:3000`. A tabela é criada automaticamente na primeira execução.

Para testar sem hardware, com o backend rodando localmente:

```bash
node simulador.js                         # uma leitura aleatória a cada 15 s
node simulador-cenarios.js bateria_baixa  # cenários: normal, temperatura_critica, bateria_baixa, sem_dados
```

### Dashboard

```bash
cd dashboard
npm install
```

Copie `dashboard/.env.example` para `dashboard/.env`, preencha `VITE_API_URL` com o endereço do backend e rode `npm run dev`. O painel abre em `http://localhost:5173`.

Nunca envie para o repositório o `config.h` preenchido nem o `.env`.

## Como citar

Use o arquivo [CITATION.cff](CITATION.cff) ou cite o TCC:

SILVEIRA, Ruan da Silva. **Sistema embarcado de monitoramento remoto para meliponicultura**. 2026. Trabalho de Conclusão de Curso (Bacharelado em Engenharia Elétrica) - Universidade do Planalto Catarinense, Lages, 2026.

## Licença

MIT. Veja [LICENSE](LICENSE).
