# Histórico de mudanças — Potiguar Apex V1

Datas no fuso America/Fortaleza. Este é o histórico público do projeto;
o código-fonte do firmware é privado.

## 2026-12-25 — Galeria e roadmap de robustez

- Fotos curadas do hardware real (Apex-3 v1.0 em bancada) na
  [galeria](docs/GALERIA.md), recortadas e sem metadados; cartaz
  antigo com versão/alegações incorretas descartado.
- Roadmap institucional de robustez iniciado no repositório privado:
  hardware, rádio/mesh com medição honesta, GPS anti-spoof/jamming,
  Secure Boot/flash encryption, caixa-preta com cadeia de custódia,
  controle de missão/auditoria, defesa RF e homologação.

## 2026-12-25 — Firmware v2.0 (privado)

### Corrigido/adicionado
- Watchdog com monitoramento funcional dos subsistemas e recuperação de
  SD/rádio após falha; boot autônomo sem espera por monitor serial.
- Log versionado e autenticado, com rotação, recuperação de escrita
  interrompida e decodificador verificador.
- Receptor pareado com validação criptográfica e anti-replay
  persistente; nonce sem reuso entre partidas.
- Qualidade de GPS (idade, precisão e satélites), testes host e
  ambiente de build reproduzível com versões fixadas.
- Validação em hardware real continua pendente; nenhum código-fonte foi
  publicado nesta vitrine.

## 2026-12-17 — Documentação pública

### Adicionado
- Este repositório-vitrine com a documentação pública do Potiguar Apex
  V1: README, arquitetura, hardware e pinagem, segurança e licença MIT
  da documentação. O firmware permanece privado.

## 2026-12-12 — Correções de auditoria do firmware

### Corrigido
- **Filas separadas:** cada posição do GPS passou a ir para o cartão SD
  e para o rádio; antes, os dois destinos disputavam a mesma fila e a
  posição ia para apenas um deles.
- **Chaves fora do código:** removidas as chaves fixas do firmware. O
  operador gera as próprias chaves por dispositivo; as antigas são
  consideradas comprometidas.
- **Falso secure boot removido:** a verificação anterior não validava a
  imagem nem bloqueava a inicialização. Para produção, Secure Boot V2
  nativo do ESP32.
- HMAC-SHA256 cobrindo IV + texto cifrado (encrypt-then-MAC).
- Nonce GCM com sal de partida + contador monotônico (anti-replay).
- Instante UTC calculado sem fuso local; validação de
  posição/data/hora do GPS; watchdog inicializado na partida.
- Retentativas do rádio reduzidas para liberar o barramento SPI mais
  rápido; preenchimento do log zerado.

### Verificação
- Script auxiliar validado; primeira compilação do firmware na bancada
  do operador, já com as chaves próprias.
