# HANDOFF.md — Estado Atual do BOOKMAN ZERO

- **Última atualização:** 2026-12-23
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
**Objetivo:** Validar o mapa inicial de pinos documentado em `HARDWARE_SPEC.md` e, após aprovação, criar o esqueleto base ESP-IDF (`app_main`, estrutura `components/` e driver inicial do MCP23017 para a matriz 8×6 com debounce).

### Estado da proposta arquitetural
- [x] Proposta preliminar de mapa GPIO e separação I2C/SPI documentada em `HARDWARE_SPEC.md`.
- [x] DEC-002 registrada como proposta, sem status de aprovação.
- [ ] Revisão crítica do Gemini.
- [ ] Aprovação explícita do proprietário.
- [ ] Conferência do esquemático/revisão exata da Waveshare ESP32-S3-Pico.
- [ ] Confirmação do modo e módulo PN532.
- [ ] Escolha e medição do display, incluindo FPC/conector/altura.
- [ ] Mapeamento elétrico da membrana e teste de diodos/ghosting/rollover.
- [ ] Definição do carregador, power path e reguladores para LiPo 1S.

### Critério de Pronto (DoD)
- [ ] Todos os GPIOs validados contra esquemático, boot/strapping, USB, PSRAM e periféricos onboard.
- [ ] Barramentos I2C e SPI validados, com níveis lógicos, pull-ups e CS separados.
- [ ] Estrutura base ESP-IDF implementada e compilando sem erros (`idf.py build`).
- [ ] Driver MCP23017 e debounce implementados e testados com a membrana real.

## Pendências / Riscos
- PN532 ainda sem interface definida; I2C está condicionado ao módulo adquirido.
- Display OLED 256×64 vs TFT permanece em aberto.
- O limite mecânico de 5 mm precisa ser verificado com componentes, conectores e fixação reais.
- A entrada de 3,7–6 V indicada para a placa não cobre toda a faixa de uma LiPo 1S; não conectar a célula diretamente sem solução de alimentação validada.
- Pinagem proposta ainda não foi confirmada no esquemático; não fabricar PCB com base apenas nesta versão.

## Última Atualização
- **Quem mexeu:** ChatGPT — proposta documental.
- **O que foi feito:** Documentados mapa preliminar de GPIO, barramentos, tarefas FreeRTOS, estrutura sugerida e riscos de alimentação/mecânica. Nenhum firmware, esqueleto ESP-IDF ou driver foi criado; nenhum build foi executado.
- **Próximo passo:** Enviar `HARDWARE_SPEC.md` e `DECISIONS.md` ao Gemini para revisão crítica. Após correções e aprovação explícita do proprietário, atualizar o handoff e autorizar Claude a implementar o escopo aprovado.
