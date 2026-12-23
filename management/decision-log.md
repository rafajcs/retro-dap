# Decision Log (ADRs) — Retro DAP

Registro cronológico de decisões arquiteturais aprovadas, alternativas avaliadas e pendências formais.

---

## DEC-001 — Escopo de Áudio Exclusivamente de Reprodução
- **Status:** Aprovada (Kickoff)
- **Decisão:** Excluir microfone, ADC e funcionalidades de gravação.
- **Justificativa:** Reduz complexidade de hardware, consumo, área de PCB e esforço de configuração de registradores.
- **Alternativa rejeitada:** Codec completo com ADC para gravação futura.

## DEC-002 — Carga Alvo da Saída P2 (`16–32 Ω`)
- **Status:** Aprovada (Kickoff)
- **Decisão:** Dimensionar estágio de saída para fones portáteis de `16–32 Ω`, exigindo avaliação de potência, distorção, ruído de fundo e proteção contra curto.
- **Alternativa rejeitada:** Suporte a fones profissionais de alta impedância (`250–600 Ω`) nesta versão.

## DEC-003 — Arquitetura Geral e Candidatos Base de Subsistemas
- **Status:** Aprovada conceitualmente (Proposta 00 — Rev. 1)
- **Decisão:** Adotar cinco blocos funcionais (Energia, Processamento, Armazenamento, Áudio, IHM) mantendo como candidatos principais:
  - Processamento: `ESP32-S3` (alternativa formal: `STM32F411CEU6`).
  - Armazenamento: `microSD` em interface `SPI` (`SDMMC` não obrigatório na v1).
  - Áudio: conjunto `TI PCM5102A + TI TPA6132A2` (sujeito a validação na Proposta 01).
  - Display: OLED monocromático `128×64` (`SSD1306`).
- **Ressalva:** Nenhuma seleção definitiva de componente ou congelamento de BOM está autorizado nesta decisão.

## DEC-004 — Orçamento Energético Preliminar e Não Congelamento da Topologia de Alimentação
- **Status:** Aprovada (Proposta 00 — Rev. 1)
- **Decisão:**
  - Adotar faixas preliminares no barramento regulado `3,3 V` de `83 mA` (nominal) e `129 mA` (conservador), com pico sem RF de `280 mA` (`[HIP]`/`[CALC]`).
  - Manter **em aberto** a escolha entre **P1 (LDO único + filtro)**, **P2 (Buck-Boost síncrono 3,3 V)** e **P3 (Dual LDO)** até obtenção das curvas reais da célula Li-Po 1S (`EEMB LP803450`/`LP103450` ou equivalente) e medição de ruído/consumo em bancada.
  - Diferenciar sempre corrente de barramento ($I_{\text{rail}}$) da corrente drenada da bateria ($I_{\text{bat}}$).
- **Pendências vinculadas:**
  - `[PENDÊNCIA]` Extrair tabelas oficiais de consumo do `ESP32-S3`, `PCM5102A`, `TPA6132A2`, eficiência PWM/PFM de Buck-Boost e curva de descarga `0,1C/0,2C` + `DCIR` da bateria.
  - `[PENDÊNCIA]` Definir requisito `RF-07` (uso durante carregamento via USB → necessidade de carregador com Power-Path).

---

## Propostas em Revisão (Ainda NÃO Aprovadas)
- **Proposta 01 (Rev. 0) — Subsistema de Áudio e Clock I²S no ESP32-S3:** Entregue para revisão do Engenheiro-Chefe; nenhuma decisão dela está vigente como requisito.
