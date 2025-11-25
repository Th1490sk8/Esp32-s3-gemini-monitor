🏠 ESP32 Monitor Ambiental com Inteligência Artificial (Google Gemini)

Este projeto é uma estação de monitoramento ambiental IoT que utiliza a Google Gemini API para analisar dados de sensores em tempo real.

O sistema lê temperatura, umidade e níveis de CO2, envia esses dados para a nuvem onde a IA analisa o conforto e riscos à saúde, e exibe tudo em um Dashboard Web hospedado no próprio ESP32.

✨ Funcionalidades

Monitoramento em Tempo Real: Leitura de sensores a cada 3 segundos.

Integração com IA: Usa o modelo gemini-2.0-flash para interpretar os dados.

Dashboard Web: Interface bonita com gráficos dinâmicos (Chart.js).

Sem Servidor Externo: Todo o site roda diretamente na memória do ESP32.

🛠️ Hardware Necessário

Microcontrolador: ESP32 (S3, WROOM, etc)

Sensor de Clima: DHT11 ou DHT22

Sensor de Gás: MQ-135 (Qualidade do Ar/CO2)

Protoboard e Jumpers

Pinagem Padrão

Sensor

Pino ESP32

DHT11

GPIO 5

MQ-135

GPIO 4

🚀 Como Usar

1. Configuração de Software

Certifique-se de ter as seguintes bibliotecas instaladas na Arduino IDE:

WiFi & HTTPClient (Padrão ESP32)

ArduinoJson (v6 ou superior)

DHT sensor library (Adafruit)

MQUnifiedsensor

2. Obter Chave API

Acesse o Google AI Studio.

Crie uma nova API Key.

Ative o faturamento (Billing) no Google Cloud Console para remover restrições de modelos (O plano gratuito cobre este uso).

3. Upload

Abra o arquivo .ino.

Edite as linhas iniciais com seu WiFi e Chave API:

const char* WIFI_SSID = "SEU_WIFI";
const char* WIFI_PASSWORD = "SUA_SENHA";
String GEMINI_API_KEY = "SUA_CHAVE_AQUI";


Carregue para o ESP32.

Abra o Monitor Serial (115200 baud) para ver o IP gerado.

Acesse o IP no navegador.

📊 Demonstração

O Dashboard exibe:

Valores instantâneos.

Opinião da IA ("O ambiente está seguro?").

Gráfico de linha duplo (Temperatura/Umidade e CO2 separados).

📄 Licença

Este projeto está licenciado sob a licença MIT.