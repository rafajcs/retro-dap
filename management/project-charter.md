# Project Charter — Retro DAP

**Versão:** 1.0  
**Última atualização:** 2026-12-22

## 1. Propósito
Desenvolver um reprodutor portátil de áudio digital com estética inspirada em dispositivos dos anos 2000, priorizando compreensão elétrica, computacional e funcional de ponta a ponta — da leitura de datasheets à placa de circuito impresso própria.

## 2. Governança e Papéis
- **Engenheiro-Chefe:** Autoridade sobre requisitos, escopo, aprovação de arquitetura, revisão das propostas e autorização de avanço entre fases.
- **Engenheiro Principal de Desenvolvimento:** Responsável por pesquisa de componentes, análise de datasheets, arquitetura de hardware, firmware, documentação técnica e planejamento/execução de testes de bancada.

## 3. Diretrizes de Engenharia
1. Não selecionar componentes sem verificação de documentação oficial.
2. Justificar escolhas por desempenho, disponibilidade, custo, consumo e complexidade.
3. Separar rigorosamente `[DOC]`, `[CALC]`, `[HIP]` e `[PENDÊNCIA]`.
4. Não assumir compatibilidade elétrica ou funcional apenas pela presença da mesma interface.
5. Projetar prototipagem modular considerando desde o início a integração futura em PCB própria.
6. Evitar funcionalidades fora do escopo aprovado.

## 4. Critério de Controle de Mudanças
Requisitos ou decisões aprovadas em `management/decision-log.md` não podem ser alterados sem proposta formal justificada e aprovação do Engenheiro-Chefe.
