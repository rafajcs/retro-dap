# Matriz de Interfaces entre Subsistemas

**Base documental:** Proposta 00 — Rev. 1 (Aprovada).  
**Tensão lógica de referência:** `3,3 V` uniforme entre MCU, microSD, OLED e conjunto de áudio candidato (`[DOC]` a confirmar em datasheets arquivados).

| Origem → Destino | Barramento | Sinais | Notas Técnicas e Restrições | Status |
| :--- | :--- | :--- | :--- | :--- |
| **USB-C → Energia / MCU** | USB 2.0 FS + VBUS | `VBUS (5V)`, `GND`, `D+`, `D-`, `CC1/CC2` | Pull-downs de `5,1 kΩ` em `CC1/CC2` obrigatórios para fornecimento de `5 V`. | Aprovado (P00) |
| **MCU ↔ microSD** | SPI | `SCK`, `MOSI`, `MISO`, `CS`, `CD` (opc.) | Fluxo contínuo WAV `16b/44,1 kHz` = `176,4 KB/s`. Detalhamento na Proposta 02. | Aprovado (P00) |
| **MCU → Áudio (Dados)** | I²S | `BCLK`, `WS`, `DOUT`, `MCLK` (opc.) | `WS = 44,1 kHz`; `BCLK = 1,4112 MHz` (16b) ou `2,8224 MHz` (32b). Em análise na Proposta 01. | Em revisão (P01) |
| **MCU → Áudio (Controle)** | GPIO / I²C (opc.) | `EN`, `XSMT` (A1) ou `SDA/SCL` (A2) | Evitar pinos de *strapping* do ESP32-S3 (`GPIO0/3/45/46`) para evitar *pops* no boot. | Em revisão (P01) |
| **MCU → Display OLED** | I²C | `SDA`, `SCL` (pull-ups `4,7 kΩ` a `3,3 V`) | Suficiente para UI retrô minimalista `128×64`. | Aprovado (P00) |
| **Botões → MCU** | GPIO (Input) | `5–6 GPIOs` | Pull-up + debounce (hardware RC e/ou firmware). | Aprovado (P00) |
| **Bateria → MCU** | ADC | `1 canal ADC` | Divisor resistivo de alta impedância (ou chaveado) para monitoramento de `VBAT` e corte seguro. | Aprovado (P00) |