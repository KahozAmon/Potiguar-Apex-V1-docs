# Segurança — Potiguar Apex V1

Este repositório contém apenas a documentação pública do projeto. O
código-fonte do firmware é privado e as chaves criptográficas de cada
dispositivo nunca são publicadas.

## Reporte responsável

Encontrou um problema de segurança no desenho descrito nesta
documentação? Reporte de forma privada, sem abrir issue pública com
detalhes exploráveis:

- LinkedIn: https://www.linkedin.com/in/joserodriguesdosantosneto
- Instagram: https://www.instagram.com/k4h0z4m0n

Descreva o problema, o impacto e, se possível, como reproduzi-lo em
laboratório. O retorno é feito pelo mesmo canal.

## Princípios do projeto

- Chaves geradas pelo operador, exclusivas por dispositivo, fora do
  código e fora de repositórios.
- Log cifrado e autenticado (AES-256 + HMAC-SHA256); alerta cifrado e
  autenticado (AES-256-GCM) com anti-replay.
- Uso em laboratório e em equipamentos do próprio operador.
