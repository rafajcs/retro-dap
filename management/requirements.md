# Requisitos do Sistema — Retro DAP

**Versão:** 1.0 (Consolidado após Proposta 00 — Rev. 1)  
**Regra:** Apenas itens com status **Aprovado** ou **Preliminar Aprovado** restringem o projeto.

## 1. Requisitos Funcionais (RF)

| ID | Descrição | Status | Origem |
| :--- | :--- | :--- | :--- |
| **RF-01** | Reproduzir arquivos de áudio no formato WAV PCM não comprimido, 16 bits, estéreo, 44,1 kHz. | Aprovado | Kickoff |
| **RF-02** | Operar exclusivamente como dispositivo de reprodução (sem entrada de microfone, ADC ou gravação). | Aprovado | Parecer Kickoff |
| **RF-03** | Ler arquivos de áudio a partir de cartão de armazenamento `microSD`. | Aprovado | Kickoff |
| **RF-04** | Fornecer saída de áudio analógica estéreo via conector P2 (`TRS 3,5 mm`). | Aprovado | Kickoff |
| **RF-05** | Disponibilizar interface homem-máquina com display e botões físicos (navegação, reprodução e volume). | Aprovado | Kickoff |
| **RF-06** | Operar alimentado por bateria recarregável interna via porta USB. | Aprovado | Kickoff / P00 |
| **RF-07** | Operar (reproduzir áudio) enquanto conectado à USB em carregamento. | **Em aberto** `[PENDÊNCIA]` | Proposta 00 Rev. 1 |

## 2. Requisitos Não Funcionais (RNF)

| ID | Descrição | Status | Origem |
| :--- | :--- | :--- | :--- |
| **RNF-01** | Priorizar acionamento de fones de ouvido portáteis na faixa de impedância de `16–32 Ω`. | Aprovado | Parecer Kickoff |
| **RNF-02** | O estágio de saída P2 deve considerar potência adequada, baixa distorção, baixo ruído de fundo e proteção contra curto-circuito na saída. | Aprovado | Parecer Kickoff |
| **RNF-03** | Meta de autonomia contínua de `8 horas` em reprodução WAV (meta preliminar de engenharia, sujeita a medição real). | Preliminar Aprovado | Parecer Kickoff / P00 Rev. 1 |
| **RNF-04** | Formato portátil de bolso, com estética minimalista retrô (display OLED monocromático como candidato inicial; dimensões mecânicas ainda abertas). | Preliminar Aprovado | Parecer Kickoff |
| **RNF-05** | Arquitetura modular para bancada com caminho claro de migração para PCB própria. | Aprovado | Kickoff |
| **RNF-06** | Toda decisão técnica crítica deve ser verificável por medição em bancada e documentada neste repositório. | Aprovado | Diretrizes GitHub |
