# HARDWARE_SPEC.md — BOOKMAN ZERO

- **Data:** 2026-12-23
- **Status:** Proposta arquitetural inicial; não aprovada para PCB nem para implementação de firmware.
- **Responsável pela proposta:** ChatGPT (Arquiteto Propositor). Revisão Gemini e aprovação do proprietário pendentes.

## 1. Base mecânica e plataforma

- **Carcaça:** Franklin Bookman DBE-440.
- **Envelope informado:** 70 × 115 mm úteis; 5 mm de altura livre.
- **Baia do LCD:** 94,5 × 24 × 3 mm. O conjunto completo (painel, FPC, conector, suporte e folgas) deve caber nesse envelope.
- **MCU principal:** Waveshare ESP32-S3-Pico (ESP32-S3R2), com ESP-IDF e FreeRTOS.
- **Alternativa:** Raspberry Pi Pico 2 W, não compatível automaticamente com as decisões de pinagem abaixo.
- **Teclado:** membrana original, matriz nominal 8×6, com MCP23017 via I2C.
- **Display:** ainda em comparação: OLED 256×64 ou TFT. Nenhuma opção está aprovada.
- **Periféricos previstos:** CC1101 Sub-GHz, PN532 NFC/RFID, IR TX/RX, buzzer, microSD opcional e LiPo 1S com power path.

## 2. Regras de validação da placa

Este mapa é preliminar. Antes de congelar a pinagem, conferir o esquemático e a revisão exata da Waveshare ESP32-S3-Pico, incluindo periféricos onboard, PSRAM, USB, LED, UART e restrições de boot/strapping.

- Preservar GPIO0 para BOOT.
- Não alocar GPIO19/20, associados ao USB nativo, sem decisão explícita.
- Tratar GPIO3, GPIO45 e GPIO46 como pinos de strapping/restritos até validar o esquemático e o comportamento de boot.
- Reservar GPIO21 para o LED RGB integrado, salvo confirmação em contrário.
- Não usar GPIO33–37 enquanto permanecerem associados à PSRAM na placa.
- Não assumir tolerância a 5 V em GPIOs.
- Manter a zona de exclusão da antena da placa livre de cobre, fios, bateria e peças metálicas conforme documentação do fabricante.

## 3. Mapa preliminar de GPIO

| GPIO | Sinal proposto | Função / observação |
|---|---|---|
| 1 | BAT_ADC | Leitura de bateria por divisor resistivo e filtro; validar faixa ADC |
| 2 | BUZZER_PWM | LEDC/PWM; usar transistor se a corrente exigir |
| 4 | IR_TX | RMT para modulação do transmissor IR |
| 5 | IR_RX | Entrada do receptor IR; validar condicionamento elétrico |
| 6 | PN532_INT | Opcional; somente se o módulo/interface escolhido expuser IRQ |
| 7 | MCP_INT | Interrupção do MCP23017 para sinalizar mudança na matriz |
| 8 | I2C_SDA | Barramento I2C compartilhado |
| 9 | I2C_SCL | Barramento I2C compartilhado |
| 10 | CC1101_GDO0 | Sinal digital configurável do CC1101 |
| 11 | SPI_MOSI | Barramento SPI compartilhado |
| 12 | SPI_SCLK | Barramento SPI compartilhado |
| 13 | SPI_MISO | Barramento SPI compartilhado |
| 14 | DISPLAY_CS | Chip-select exclusivo do display |
| 15 | CC1101_CS | Chip-select exclusivo do CC1101 |
| 16 | SD_CS | Chip-select exclusivo do microSD, se instalado |
| 17 | DISPLAY_DC | Data/command do display, se exigido pelo modelo |
| 18 | DISPLAY_RST | Reset do display, se exigido pelo modelo |

GPIOs não listados permanecem sem alocação nesta proposta. A tabela não substitui validação elétrica, de boot ou do esquemático.

## 4. Barramento I2C

- **SDA/SCL propostos:** GPIO8/GPIO9.
- **MCP23017:** endereço inicial sugerido 0x20; confirmar A0/A1/A2 por ligação física e datasheet.
- **PN532:** I2C apenas se o módulo adquirido oferecer explicitamente esse modo. Confirmar seleção de interface, endereço, tensão lógica e disponibilidade de IRQ.
- Pull-ups devem ir para 3,3 V. Verificar resistores já presentes nos breakouts para evitar pull-up equivalente excessivamente baixo por paralelismo.
- Definir frequência conservadora após verificar todos os dispositivos, comprimento dos fios e capacitância do barramento.
- ISR do MCP23017 deve apenas notificar uma tarefa; não executar transações I2C dentro da ISR.
- Acesso ao barramento deve ser serializado por mutex ou por uma única tarefa proprietária do I2C.

## 5. Barramento SPI

- **MOSI/SCLK/MISO:** GPIO11/GPIO12/GPIO13.
- **CS independentes:** display GPIO14, CC1101 GPIO15, microSD GPIO16.
- Garantir que apenas um CS esteja ativo por vez.
- Configurar modo SPI, frequência e temporização individualmente conforme datasheets dos dispositivos.
- Confirmar se o display selecionado realmente usa SPI e se o módulo microSD será instalado.
- Acesso concorrente deve ser gerenciado pelo driver SPI do ESP-IDF; não manipular manualmente CS durante transações concorrentes.

## 6. Teclado 8×6 e MCP23017

O MCP23017 fornece 16 GPIOs; a matriz nominal utiliza 14 (8 linhas + 6 colunas), deixando 2 disponíveis.

- Identificar continuidade e orientação real da membrana antes de definir quais pinos do expansor serão linhas e colunas.
- Não presumir a ordem física das teclas nem a existência de diodos.
- Fazer varredura de uma linha por vez e ler as colunas, com estados elétricos seguros para evitar curto entre saídas.
- Testar ghosting, rollover e combinações simultâneas. Se a membrana não tiver diodos, documentar limitações de teclas simultâneas.
- Debounce deve ser configurável e calibrado por medição; não fixar um tempo sem teste.
- Configurar IOCON, GPINTEN, INTCON e DEFVAL de acordo com a estratégia escolhida. A interrupção sinaliza atividade; a leitura/varredura confirma as teclas.
- A tarefa de teclado publica eventos por fila ou mecanismo equivalente, sem bloquear tarefas de rádio ou interface.

## 7. Organização sugerida do firmware

Estrutura proposta para futura implementação ESP-IDF (não criada nesta etapa):

```text
main/
  app_main.c
components/
  bus/
  keyboard/
  nfc/
  radio_cc1101/
  display/
  infrared/
  power/
  buzzer/
```

Interfaces iniciais sugeridas (assinaturas ilustrativas; não são código final):

- `esp_err_t board_init(void);`
- `esp_err_t bus_i2c_init(void);`
- `esp_err_t bus_spi_init(void);`
- `esp_err_t mcp23017_init(uint8_t address);`
- `esp_err_t keyboard_init(void);`
- `void keyboard_task(void *arg);`
- `void ui_task(void *arg);`
- `void radio_task(void *arg);`
- `void nfc_task(void *arg);`
- `void power_task(void *arg);`

## 8. Recursos FreeRTOS propostos

| Tarefa | Responsabilidade | Coordenação |
|---|---|---|
| keyboard_task | Varredura, debounce e eventos de teclas | Notificação do MCP; fila de eventos |
| ui_task | Estado da interface e atualização do display | Recebe eventos por fila |
| radio_task | Operações CC1101 | Driver SPI e transações serializadas |
| nfc_task | Operações PN532 | Acesso I2C serializado |
| power_task | Amostragem e cálculo da bateria | ADC em intervalos moderados |

- A quantidade e as prioridades das tarefas devem ser ajustadas por medição; não criar tarefas para operações triviais.
- ISRs devem ser curtas e usar APIs `FromISR` quando aplicável.
- Evitar polling agressivo, esperas ocupadas e compartilhamento de estruturas sem sincronização.
- Definir timeouts e política de recuperação para falhas de barramento e periféricos.
- `app_main` deve inicializar placa, alimentação/barramentos e componentes, verificar erros e iniciar as tarefas somente após dependências prontas.

## 9. Alimentação e proteção

- Bateria prevista: LiPo 1S protegida, com carregador e power path adequados.
- A entrada de alimentação da placa Waveshare é documentada como 3,7–6 V no pad de 5 V; uma célula 1S varia abaixo de 3,7 V durante a descarga. Portanto, não ligar a LiPo diretamente nesse pad sem regulador/boost-buck validado para toda a faixa de tensão e corrente.
- Definir carregador, power path, proteção contra sobrecorrente/subtensão e reguladores somente após orçamento de consumo.
- Medir picos com ESP32 transmitindo, CC1101, display e microSD ativos. Dimensionar reguladores, trilhas, bateria e desacoplamento para os picos.
- Dimensionar divisor resistivo da bateria para a faixa ADC e limitar corrente; calibrar leitura.
- IR LED e buzzer podem exigir transistor/MOSFET; não alimentar cargas de potência diretamente por GPIO.
- Confirmar níveis lógicos e alimentação de cada breakout; conversores de nível podem ser necessários.

## 10. Restrições mecânicas e RF

- Não assumir que módulos breakout cabem no limite de 5 mm; headers verticais podem inviabilizar o fechamento da carcaça.
- Preferir PCB, conectores e componentes de perfil baixo; prever isolamento contra curto e fixação mecânica.
- Display precisa caber no envelope completo de 94,5 × 24 × 3 mm, incluindo FPC/conector e tolerâncias. OLED 256×64 e TFT permanecem opções em avaliação, não decisões.
- Manter antenas e zonas de exclusão conforme fabricantes; testar coexistência e alcance com a carcaça fechada.
- Validar posicionamento de antena CC1101 e ESP32, interferência, aterramento e desempenho RF em protótipo.

## 11. Pendências obrigatórias antes de congelar a PCB

1. Anexar/conferir o esquemático e a revisão exata da Waveshare ESP32-S3-Pico.
2. Confirmar o módulo PN532 adquirido e seu modo de interface.
3. Escolher display após medir painel, FPC, conector, suporte e altura.
4. Mapear eletricamente a membrana e testar diodos/ghosting/rollover.
5. Fechar arquitetura de bateria, carregador, power path e reguladores.
6. Verificar pull-ups, níveis lógicos, corrente e frequência de cada barramento.
7. Fazer revisão de pinagem, boot, USB, PSRAM, RF e montagem mecânica.

## 12. Critério de aceitação desta proposta

Esta documentação organiza uma hipótese de arquitetura; não comprova pinagem, compilação, funcionamento de drivers, autonomia, encaixe mecânico, desempenho RF ou conformidade regulatória. A proposta só pode ser marcada como aprovada após revisão crítica do Gemini e aprovação explícita do proprietário. A implementação por Claude deve seguir a versão aprovada, não esta proposta ainda pendente.

