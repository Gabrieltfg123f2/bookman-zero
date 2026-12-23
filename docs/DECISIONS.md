# DECISIONS.md — Registro de Modificações e Arquitetura

Toda mudança relevante de hardware, pinagem ou firmware deve ser registrada aqui com o motivo técnico.

## Modelo de Registro (copie e cole para cada nova decisão)
### [DEC-XXX] Título curto da decisão
- **Data:** AAAA-MM-DD
- **Status:** Proposta | Aprovada | Substituída
- **Autor / Revisor:** ChatGPT -> Gemini
- **O que mudou:** (ex.: antes era X, agora é Y)
- **Por que esta ideia é melhor:** (vantagem técnica real: menos pinos, menor consumo, mais estável, cabe na carcaça, etc.)
- **Alternativa descartada:** (o que foi considerado e por que perdeu)
- **Impacto:** (arquivos ou módulos afetados)

---

## Decisões Iniciais

### [DEC-001] Fluxo de 3 IAs com Git como fonte única
- **Data:** 2026-12-22
- **Status:** Aprovada
- **Autor / Revisor:** Gabriel
- **O que mudou:** Arquitetura definida por ChatGPT -> revisão crítica pelo Gemini -> código pelo Claude.
- **Por que esta ideia é melhor:** Evita retrabalho e erros de pinagem antes de gerar código, além de economizar o limite gratuito do Claude.
- **Alternativa descartada:** Usar uma única IA para tudo ou deixar as duas mexerem no código ao mesmo tempo.
- **Impacto:** `docs/HARDWARE_SPEC.md`, `docs/HANDOFF.md`, `docs/DECISIONS.md`.

### [DEC-002] Mapa inicial de GPIO e separação dos barramentos
- **Data:** 2026-12-23
- **Status:** Proposta — aguardando revisão do Gemini e aprovação do proprietário.
- **Autor / Revisor:** ChatGPT (proposta) -> Gemini (revisão pendente).
- **O que mudou:** Foi documentada uma alocação preliminar de GPIO para teclado MCP23017, PN532 condicionado a I2C, CC1101, display, IR, buzzer e medição de bateria. I2C fica em GPIO8/9; SPI em GPIO11/12/13 com CS separados em GPIO14/15/16.
- **Por que esta ideia é melhor:** Separa periféricos de controle no I2C e dispositivos de maior fluxo no SPI, com chip-select individual; mantém funções de USB, BOOT, LED integrado e pinos reservados pela placa fora da alocação inicial. O MCP23017 reduz a quantidade de GPIO do MCU necessária para a matriz 8×6.
- **Alternativa descartada:** Colocar todos os periféricos no mesmo barramento ou conectar diretamente as 48 posições da matriz ao MCU. A primeira opção não respeita os protocolos dos módulos e a segunda excede o orçamento de GPIO e aumenta o roteamento.
- **Impacto:** `docs/HARDWARE_SPEC.md`; futura estrutura `components/bus`, `components/keyboard`, `components/nfc`, `components/radio_cc1101`, `components/display`, `components/infrared`, `components/power` e `components/buzzer`.
- **Riscos/limites:** O mapa depende de conferência do esquemático e da revisão exata da placa; PN532-I2C, display, alimentação, matriz e pull-ups permanecem pendentes. Não autoriza fabricação da PCB nem implementação antes da revisão e aprovação.
