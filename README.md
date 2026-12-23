# Retro Digital Audio Player (Retro DAP)

Player portátil de áudio digital com estética retrô, projetado a partir do zero em arquitetura eletrônica, circuitos de sinais mistos, firmware embarcado e PCB própria. O foco do projeto é o domínio de fundamentos de engenharia, rastreabilidade de decisões e validação experimental em bancada.

## Escopo Atual (Marco 1)
- **Função:** Reprodução exclusivamente (sem microfone, ADC ou gravação).
- **Formato alvo inicial:** WAV PCM, 16 bits, estéreo, 44,1 kHz (`176,4 KB/s` / `1,4112 Mbps`).
- **Saída de áudio:** Conector P2 (TRS 3,5 mm), priorizando fones de `16–32 Ω`.
- **Autonomia:** Meta preliminar de `8 horas` (em validação).
- **Interface:** Display OLED monocromático (`128×64`, candidato inicial) e botões físicos.

## Estado do Projeto
| Entrega | Escopo | Status |
| :--- | :--- | :--- |
| **Proposta 00 (Rev. 1)** | Arquitetura Geral e Orçamento de Energia | **Aprovada** *(topologia e BOM de energia ainda em aberto)* |
| **Proposta 01 (Rev. 0)** | Subsistema de Áudio e Clock I²S no ESP32-S3 | **Em revisão** |
| **Proposta 02** | Armazenamento (`microSD`) e Firmware (Buffering/DMA) | Planejada |
| **Proposta 03** | Integração, Esquemático, BOM definitiva e PCB | Planejada |

## Estrutura do Repositório
```text
retro-dap/
├── README.md
├── management/          # Charter, requisitos, roadmap e log de decisões
├── architecture/        # Diagramas, arquitetura de hardware e interfaces
├── hardware/
│   ├── datasheets/      # PDFs oficiais dos CIs avaliados (com revisão)
│   ├── schematics/      # Esquemáticos elétricos
│   ├── pcb/             # Layout e arquivos de fabricação
│   └── bom/             # Listas de materiais versionadas
├── firmware/            # Código embarcado e configurações de build
├── tests/               # Planos de validação e resultados medidos em bancada
└── research/            # Notas técnicas e investigações preliminares
```

## Convenção de Evidência Técnica
Toda afirmação quantitativa ou de comportamento de hardware neste repositório utiliza as tags:
- **`[DOC]`**: Dado verificado em datasheet oficial, Technical Reference Manual (TRM) ou norma.
- **`[CALC]`**: Resultado derivado matematicamente a partir de dados ou hipóteses explícitas.
- **`[HIP]`**: Hipótese de regime operacional ou estimativa preliminar sujeita a validação.
- **`[PENDÊNCIA]`**: Informação oficial ou medição experimental ainda pendente.

## Regras de Governança
- Propostas em revisão **não constituem requisitos aprovados**.
- Toda decisão técnica aprovada é registrada em `management/decision-log.md`.
- Estimativas nunca substituem medições experimentais (`tests/test-results.md`).
