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
