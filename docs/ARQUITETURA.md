# Arquitetura — Potiguar Apex V1

Documento público de alto nível. O código-fonte do firmware é privado;
aqui está o desenho do sistema, sem chaves, segredos ou parâmetros
internos do dispositivo.

## Visão geral

O Potiguar Apex V1 é um registrador de posição defensivo baseado em
ESP32. Ele lê posição, data/hora UTC e velocidade de um GPS NEO-6M e
entrega cada posição a dois destinos independentes:

1. **Log persistente cifrado** em cartão microSD — o histórico completo,
   legível apenas com as chaves do dispositivo.
2. **Alerta compacto cifrado** via rádio NRF24L01+ — aviso em tempo real
   para um receptor próximo, sem expor a posição a quem apenas escuta o
   canal.

## Componentes e fluxo

```text
GPS NEO-6M ──UART2──▶ tarefa de leitura GPS
                        ├─▶ fila de log ──▶ tarefa SD ──▶ /log.bin cifrado
                        └─▶ fila de alerta ──▶ tarefa NRF24 ──▶ rádio
```

- **Tarefa de leitura GPS:** valida posição, data e hora antes de aceitar
  uma leitura; posições inválidas são descartadas.
- **Filas separadas:** log e alerta têm filas próprias. Cada posição vai
  para os dois destinos — nenhum consome a posição do outro.
- **Barramento SPI compartilhado:** SD e NRF24 dividem o VSPI; o acesso é
  serializado por mutex, e as retentativas do rádio são limitadas para
  não travar o barramento.
- **Watchdog:** inicializado na partida, antes das tarefas, para que uma
  tarefa travada reinicie o dispositivo em vez de congelá-lo.

## Segurança do log (SD)

- Cada registro versionado é cifrado com **AES-256-CBC** com IV próprio.
- A integridade é garantida por **HMAC-SHA256** sobre cabeçalho, IV e
  texto cifrado (encrypt-then-MAC): qualquer adulteração do cartão é
  detectável na leitura, antes de decifrar. Há rotação de arquivo e
  recuperação de escrita interrompida.
- O conteúdo inclui instante UTC, latitude, longitude e velocidade.

## Segurança do alerta (rádio)

- Pacote compacto cifrado e autenticado com **AES-256-GCM**.
- O nonce combina um contador de partidas persistente com um contador
  de pacotes, sem reuso entre reinicializações; o cabeçalho do pacote é
  autenticado junto ao payload. O receptor pareado valida a
  autenticação e rejeita pacotes repetidos ou fora de ordem com estado
  persistente próprio (**anti-replay**).

## Gestão de chaves

- Três chaves de 32 bytes, geradas pelo operador e exclusivas de cada
  dispositivo, ficam fora do código-fonte e fora de qualquer
  repositório.
- O firmware só compila depois que o operador configura as próprias
  chaves — não existem chaves padrão utilizáveis.

## Integridade de boot

O firmware não implementa secure boot próprio. Para uso em produção, a
recomendação é o **Secure Boot V2 nativo do ESP32**, seguindo a
documentação oficial da Espressif, com a chave de assinatura guardada
fora do repositório.

## Uso

Projeto de laboratório e uso autorizado, nos equipamentos do próprio
operador.
