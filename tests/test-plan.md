# Plano de Validação em Bancada — Retro DAP

**Regra:** Cada teste deve registrar instrumentos, condições ambientais/tensão e valores reais em `tests/test-results.md`.

## Bloco E — Energia e Integridade de Alimentação *(Origem: Proposta 00 — Rev. 1, Aprovada)*

| ID | Objetivo | Setup / Instrumentos | Critério de Validação |
| :--- | :--- | :--- | :--- |
| **TE-01** | Medição real de $I_{\text{rail}}$ e $I_{\text{bat}}$ | Multímetro True-RMS / analisador de corrente em série com rail `3,3 V` e entrada `VBAT` (`4,1 V`, `3,7 V`, `3,2–3,5 V`). | Comparar consumo medido com faixas `83–129 mA` (`[HIP]`) e recalcular autonomia real para `8 h`. |
| **TE-02** | Estabilidade sob transientes do microSD | Osciloscópio acoplado em AC no rail `3,3 V` junto ao MCU e slot microSD. | Afundamento $\Delta V$ inferior a `50 mV` em bursts de inicialização e leitura contínua. |
| **TE-03** | Comparativo de dropout e ruído (`P1` vs. `P2` vs. `P3`) | Fonte de bancada varrendo `VBAT` de `4,2 V` a `3,1 V` sob carga digital ativa + leitura na saída P2. | Registrar ponto exato de queda de PSRR em LDO e espectro de ripple em Buck-Boost para embasar a decisão de topologia. |
| **TE-04** | Verificação térmica do regulador | Termopar / câmera térmica em pior caso de $V_{\text{IN}}$ (incluindo `5 V` USB se `RF-07` aprovado). | Manter margem térmica segura abaixo de $T_{J,\text{max}}$ do componente. |

## Bloco A — Subsistema de Áudio e Clock I²S *(Origem: Proposta 01 — Rascunho / Aguardando Aprovação)*
- `[PENDÊNCIA]` Consolidar testes `T1` a `T6` (clock/jitter I²S, travamento PLL do DAC, casamento de ganho em `16/32 Ω`, ruído/pop-click, proteção contra curto e consumo isolado do áudio) após aprovação da Proposta 01.
