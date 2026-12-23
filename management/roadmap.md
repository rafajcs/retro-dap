# Roadmap Técnico — Retro DAP

Marcos sequenciais orientados por dependências técnicas (sem prazos rígidos artificiais).

## Fase 0 — Arquitetura Geral e Energia (Proposta 00) — *Concluída (Rev. 1 Aprovada)*
- [x] Definição de escopo inicial e requisitos base.
- [x] Diagrama de blocos e matriz preliminar de interfaces.
- [x] Modelagem energética ($I_{\text{rail}}$ vs. $I_{\text{bat}}$, dropout de LDO vs. Buck-Boost).
- [x] Estruturação do repositório GitHub como fonte de verdade.
- [ ] `[PENDÊNCIA]` Liquidação das tabelas oficiais em `hardware/datasheets/`.

## Fase 1 — Subsistema de Áudio e Clock I²S (Proposta 01) — *Em Revisão*
- [x] Elaboração da Proposta 01 (DAC vs. Codec, análise matemática de clock I²S no ESP32-S3, dimensionamento P2 `16–32 Ω`, plano de testes).
- [ ] Revisão e aprovação pelo Engenheiro-Chefe.
- [ ] Execução dos testes de bancada isolados de áudio (tons sintéticos em RAM, sem microSD).

## Fase 2 — Armazenamento e Firmware (Proposta 02) — *Planejada*
- **Dependência:** Aprovação da Proposta 01.
- [ ] Especificação da leitura `microSD` via `SPI`, sistema de arquivos (`FAT32`) e estratégia de buffering/DMA.
- [ ] Arquitetura de firmware (tarefas, máquina de estados, IHM OLED + botões).
- [ ] Validação de reprodução contínua de WAV `16-bit / 44,1 kHz` sem *underruns*.

## Fase 3 — Fechamento de Energia, Integração e PCB (Proposta 03) — *Planejada*
- **Dependência:** Medições reais de consumo, ruído (P1 vs. P2 vs. P3) e validação do protótipo modular completo.
- [ ] Congelamento da topologia de alimentação e da BOM definitiva.
- [ ] Esquemático completo e revisão de integridade de sinal / retornos de terra.
- [ ] Layout de PCB (domínios digital e analógico), verificação DRC e geração de arquivos de fabricação.
- [ ] Montagem, bring-up e validação final contra `management/requirements.md`.
