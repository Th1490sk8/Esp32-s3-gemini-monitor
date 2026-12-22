# Monitor Ambiental com ESP32 e Gemini

O ESP32 mede temperatura, umidade e qualidade do ar, e pede ao Gemini, a IA do Google, uma análise curta sobre conforto e riscos à saúde. Tudo aparece em um painel web que roda no próprio ESP32.

![Painel com temperatura, umidade, CO2, texto de análise e gráfico](docs/painel.png)

*Tela do projeto com leituras e texto de exemplo.*

## O que ele faz

- Lê os sensores a cada 3 segundos.
- Envia as leituras ao Gemini a cada 30 segundos e mostra a resposta em 2 frases.
- Desenha gráficos das últimas leituras, com Chart.js.
- Dispensa servidor externo: a página fica gravada no ESP32. A internet é usada para o Gemini e para carregar os gráficos.

## Peças e ligações

| Peça | Ligação no ESP32-S3 |
|---|---|
| DHT11 (dados) | GPIO 5 |
| MQ-135 (A0) | GPIO 4, com o sensor alimentado em 3V3 |

**Vai usar um ESP32 comum (WROOM)?** Nele, o GPIO 4 não faz leitura analógica com o Wi-Fi ligado. Ligue o MQ-135 no GPIO 34 e mude `MQ135_PIN` no código.

## Como usar

1. Na Arduino IDE, instale o suporte às placas ESP32 e as bibliotecas `DHT sensor library`, `Adafruit Unified Sensor`, `MQUnifiedsensor` e `ArduinoJson`.
2. Crie uma chave de API no [Google AI Studio](https://aistudio.google.com/apikey).
3. Crie um sketch novo e cole nele o conteúdo de [`ESP32S3_gemini_monitor.txt`](ESP32S3_gemini_monitor.txt).
4. Preencha `WIFI_SSID`, `WIFI_PASSWORD` e `GEMINI_API_KEY`. Não publique o arquivo com esses dados.
5. Troque o modelo em `MODELO_USADO`. O `gemini-2.0-flash`, que está no código, foi [descontinuado pelo Google](https://ai.google.dev/gemini-api/docs/deprecations). O substituto indicado é o `gemini-3.6-flash`:

   ```cpp
   String MODELO_USADO = "models/gemini-3.6-flash";
   ```

6. Grave no ESP32, abra o Monitor Serial em 115200 e digite no navegador o IP que aparecer.

Uma análise a cada 30 segundos dá quase 3 mil pedidos por dia. Confira o limite da sua conta no Google e, se precisar, aumente o intervalo de `30000` no `loop()`.

## Limitações

- O valor de CO2 é uma estimativa. O MQ-135 reage a vários gases, e o código usa uma calibração fixa (`setR0(10.0)`). Não use para decisões de segurança.
- A análise é gerada por IA e pode errar.
- A conexão com o Gemini não confere o certificado do servidor (`setInsecure()`), o que é aceitável só em protótipo.

## Licença

MIT.
