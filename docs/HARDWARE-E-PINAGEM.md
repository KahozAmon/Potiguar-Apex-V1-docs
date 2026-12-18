# Hardware e pinagem — Potiguar Apex V1

Firmware ESP32 defensivo de registro e alerta de posição. Documentação pública; o código-fonte do firmware é
privado. Documento de bancada para montagem e manutenção.

## Módulos

| Módulo | Função | Interface |
|---|---|---|
| ESP32 DevKit V1 | Controlador, FreeRTOS, criptografia (mbedTLS) | — |
| GPS NEO-6M | Posição, data/hora UTC e velocidade | UART2, 9600 baud |
| Cartão microSD | Log cifrado `/log.bin` | VSPI |
| NRF24L01+ | Alerta compacto cifrado via rádio | VSPI (barramento compartilhado) |

## Pinagem

| Módulo | Sinal | GPIO |
|---|---|---|
| GPS NEO-6M | TX2 | 17 |
| GPS NEO-6M | RX2 | 16 |
| SD | CS | 5 |
| SD | SCK | 18 |
| SD | MOSI | 23 |
| SD | MISO | 19 |
| NRF24L01+ | CE | 14 |
| NRF24L01+ | CSN | 27 |

SD e NRF24 compartilham o barramento VSPI (SCK/MOSI/MISO); o acesso é
serializado por mutex no firmware. Alimente o NRF24L01+ com 3,3 V estável e
capacitor de desacoplamento próximo ao módulo — queda de tensão é a causa
mais comum de falha de transmissão nesse rádio.

## Parâmetros do firmware

- Baud do GPS: 9600.
- Filas: log (SD) com 20 itens; alerta (rádio) com 10 itens.
- Arquivo de log: `/log.bin`, registros fixos de 96 bytes
  (IV 16 + payload AES-256-CBC 48 + HMAC-SHA256 32).
- Alerta: pacote de 29 bytes AES-256-GCM com nonce de sal de boot +
  contador monotônico; o receptor rejeita contador repetido ou menor.

## Bibliotecas

TinyGPS++, RF24, SD/SPI do core ESP32 Arduino, mbedTLS e FreeRTOS do
ESP-IDF. Fixe as versões usadas no seu ambiente ao compilar e registre-as
aqui quando a bancada estiver estável.

## Antes de compilar

As chaves são configuradas pelo operador no repositório privado do
   firmware, com chaves próprias geradas por dispositivo.



Uso apenas em laboratório e equipamentos/redes do próprio operador.
