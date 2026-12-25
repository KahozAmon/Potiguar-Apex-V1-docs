# Potiguar Apex V1 — Documentação pública

Firmware ESP32 **defensivo** de registro e alerta de posição, de
**José Rodrigues dos Santos Neto**. Lê um GPS NEO-6M, grava o histórico de
posições cifrado em cartão SD e envia alertas compactos cifrados via rádio
NRF24L01+.

> **Este repositório contém apenas a documentação pública do projeto.**
> O código-fonte do firmware é privado e não é distribuído aqui — no mesmo
> modelo da vitrine pública do
> [Safe Core SOC Lab](https://github.com/KahozAmon/Safe-Core-SOC-Lab-).

## O que o dispositivo faz

- **Registra posição com confidencialidade:** cada posição (data/hora UTC,
  latitude, longitude e velocidade) é gravada no cartão SD cifrada com
  AES-256 e autenticada com HMAC-SHA256. Sem as chaves do dispositivo, o
  cartão não revela o histórico.
- **Alerta por rádio de curto alcance:** a mesma posição é enviada em pacote
  compacto cifrado com AES-256-GCM via NRF24L01+, com proteção
  anti-replay — um pacote capturado não pode ser reenviado como se fosse novo.
- **Roda em tempo real:** tarefas FreeRTOS separam leitura do GPS, gravação
  no SD e transmissão, com filas independentes para que nenhum destino
  roube a posição do outro.
- **Chaves fora do código:** as chaves criptográficas são geradas pelo
  operador, exclusivas de cada dispositivo, e nunca fazem parte do
  repositório.

É um projeto de laboratório e uso autorizado, nos equipamentos do próprio
operador — pensado para estudo de telemetria segura em hardware embarcado
de baixo custo.

## Arquitetura resumida

```text
GPS NEO-6M ──UART──▶ ESP32 (FreeRTOS)
                        ├─▶ fila de log ──▶ cartão SD (log cifrado AES-256 + HMAC)
                        └─▶ fila de alerta ──▶ NRF24L01+ (pacote AES-256-GCM)
```

Detalhes em [docs/ARQUITETURA.md](docs/ARQUITETURA.md), a montagem em
[docs/HARDWARE-E-PINAGEM.md](docs/HARDWARE-E-PINAGEM.md) e fotos do
hardware real em [docs/GALERIA.md](docs/GALERIA.md) — Potiguar
Apex-3 v1.0 em testes de bancada, com o GPS integrado depois.

## Hardware

| Módulo | Função |
|---|---|
| ESP32 DevKit V1 | Controlador, FreeRTOS e criptografia (mbedTLS) |
| GPS NEO-6M | Posição, data/hora UTC e velocidade |
| Cartão microSD | Log cifrado persistente |
| NRF24L01+ | Alerta compacto cifrado via rádio |

## Estado do projeto

- Firmware v2.0 corrigido após auditoria interna em dezembro de 2026:
  filas separadas por destino, chaves fora do código, log versionado e
  autenticado com rotação e recuperação de escrita interrompida,
  decodificador verificador, receptor pareado com anti-replay
  persistente, watchdog com monitoramento funcional, testes host e
  ambiente de build reproduzível.
- Validação em hardware real ainda pendente: compilação na bancada do
  operador, com as chaves próprias do dispositivo, e medições de rádio,
  consumo e recuperação de falha.
- Para produção, a recomendação é ativar o Secure Boot V2 nativo do
  ESP32, com a chave de assinatura fora de qualquer repositório.

Histórico completo em [CHANGELOG.md](CHANGELOG.md).

## Autor e links

**José Rodrigues dos Santos Neto** — Técnico em Telecomunicações (CRT-RN),
Tecnólogo em Gestão da Tecnologia da Informação — FASUL Educacional, especialista em Segurança da Informação e em
Engenharia de Redes e Telecomunicações, candidato ao Mestrado em Sistemas
de Telecomunicações do PPgEEC/UFRN, criador do Safe Core SOC Lab.

- Safe Core SOC Lab: https://safecoresec.com.br
- LinkedIn: https://www.linkedin.com/in/joserodriguesdosantosneto
- Instagram: https://www.instagram.com/k4h0z4m0n

## Licença

A documentação deste repositório é distribuída sob a
[licença MIT](LICENSE) © 2026 José Rodrigues dos Santos Neto. O
código-fonte do firmware permanece privado.
