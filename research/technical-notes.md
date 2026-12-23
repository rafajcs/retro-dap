# Notas Técnicas e Pendências de Pesquisa

## Pendências Documentais Prioritárias (`hardware/datasheets/`)
Baixar e arquivar os PDFs oficiais registrando código exato e número de revisão antes de fechar qualquer BOM:

1. **Espressif `ESP32-S3` Series Datasheet & TRM:**
   - `[PENDÊNCIA]` Tabela de consumo em Modem-sleep (`80 MHz`, `160 MHz`, `240 MHz`, RF off).
   - `[PENDÊNCIA]` Fórmulas e registradores do divisor fracionário I²S (`X`, `Y`, `Z`, `YN1`) e tolerância do cristal de `40 MHz` no `ESP32-S3-WROOM-1`.
2. **Texas Instruments `PCM5102A` (`SLAS764`):**
   - `[PENDÊNCIA]` Tabela de taxas `BCK` suportadas em modo PLL interna (`SCK = GND`), consumo detalhado (`AVDD + CPVDD + DVDD`) em `44,1/48 kHz` e `PSRR`.
3. **Texas Instruments `TPA6132A2` (`SLOS597`):**
   - `[PENDÊNCIA]` Encapsulamento/pinout, potência `THD+N = 1%` em `VDD = 3,3 V` (`16 Ω` e `32 Ω`), $R_{\text{in}}$ por configuração `G0/G1`, `PSRR`, `I_DDQ` e tempo de startup.
4. **Célula Li-Po 1S (`EEMB LP803450` / `LP103450`):**
   - `[PENDÊNCIA]` Curvas de descarga em `0,1C` e `0,2C`, `DCIR` máximo e tensão de corte do PCM.
5. **Reguladores (`TLV75533P` / `LP5907` / `TPS63001` / `TPS63020`):**
   - `[PENDÊNCIA]` Curvas de dropout (`100–300 mA`), $R_{\theta JA}$ e eficiência em `80–130 mA` (PWM forçado vs. PFM).