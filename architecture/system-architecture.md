# Arquitetura de Sistema e Orçamento Energético

**Base documental:** Proposta 00 — Rev. 1 (Aprovada).  
**Status da topologia de energia:** Em aberto (P1, P2 e P3 em avaliação).

## 1. Diagrama de Blocos Funcional

```text
                +---------------------+
  USB-C (5V) -->| Carregador Li-Po 1S |<--> [ Bateria Li-Po 1S (3,0-4,2V + PCM) ]
                +----------+----------+
                           | VBAT
                           v
                +---------------------+
                | Estágio de Regulação|  (P1: LDO único | P2: Buck-Boost | P3: Dual LDO)
                |     3,3 V Rail(s)   |
                +----+-----------+----+
                     | 3,3V Dig  | 3,3V Ana (isolado ou filtrado)
                     v           v
+------------+   +---+-----------+---+   I2S (BCLK/WS/DOUT)   +-----------------------+
|  microSD   |<->|     MCU Candidato |----------------------->|  Subsistema de Áudio  |
|   (SPI)    |   |     ESP32-S3      |   GPIOs (EN, XSMT)     | (PCM5102A+TPA6132A2*) |
+------------+   | (Alt: STM32F411)  |                        +-----------+-----------+
                 +----+---------+----+                                    | P2 (16-32 Ohm)
                      | I2C     | GPIOs + ADC                             v
                      v         v                                   [ Fones TRS ]
              +------------+  +-------------------+
              | OLED 128x64|  | 5-6 Botões + VBAT |
              | (SSD1306)  |  +-------------------+
              +------------+
