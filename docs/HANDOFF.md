# HANDOFF.md — Estado Atual do BOOKMAN ZERO

- **Última atualização:** 2026-12-22
- **Fase atual:** Etapa 1 — Definição da Arquitetura Base e Esqueleto do Firmware
- **Consenso ChatGPT + Gemini:** [ ] Pendente | [ ] Aprovado

## Contexto Fixo do Projeto
- **Carcaça:** Franklin DBE-440 (70 × 115 mm úteis, 5 mm altura livre; baia do LCD 94,5 × 24 × 3 mm).
- **MCU alvo:** Waveshare ESP32-S3-Pico (principal) / alternativa: Raspberry Pi Pico 2 W.
- **Teclado:** Membrana original (matriz 8×6) via expansor I2C MCP23017.
- **Display:** Em comparação antes da PCB (OLED 256×64 vs TFT).
- **Módulos planejados:** CC1101 (Sub-GHz), PN532 (NFC/RFID), IR TX/RX, Buzzer, microSD opcional, LiPo 1S com power path.
- **Framework:** ESP-IDF / FreeRTOS.

## Tarefa Atual (TAREFA 01)
**Objetivo:** Fechar o mapa inicial de pinos (`HARDWARE_SPEC.md`) sem conflito de barramentos + criar o esqueleto base do projeto ESP-IDF (`app_main`, estrutura de pastas `components/` e driver inicial do MCP23017 para leitura da matriz 8×6 com debounce).

### Critério de Pronto (DoD)
- [ ] Todos os GPIOs alocados sem conflito de boot/strapping do ESP32-S3.
- [ ] Barramento I2C (MCP23017 / PN532 se I2C) e SPI (CC1101 / Display / SD) documentados com pull-ups e CS separados.
- [ ] Estrutura base compilando sem erros (`idf.py build`).

## Pendências / Dúvidas Abertas
- Confirmar se o PN532 vai operar em I2C ou SPI.
- Confirmar escolha final do display (OLED 256×64 vs TFT) antes de travar a PCB.

## Última Atualização (preencher após cada IA)
- **Quem mexeu:** —
- **O que foi feito:** —
- **Próximo passo:** Enviar este arquivo + HARDWARE_SPEC.md para o ChatGPT propor a Tarefa 01.
