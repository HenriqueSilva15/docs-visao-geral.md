# Sprint 04

## 1. Identificacao
- Numero: 04
- Periodo: 29/09/2026 a 13/10/2026
- Data limite: 13/10/2026
- Tag da entrega: sprint-04
- Link da tag: [Inserir URL da tag sprint-04 no GitHub]
- Link do GitHub Project: [Inserir URL do GitHub Project]
- Link da aplicacao publicada, quando houver: N/A (`src/index.html`)

## 2. Objetivo especifico da sprint
Organizar internamente a solução aplicando princípios de projeto (responsabilidade, modularidade, coesão, baixo acoplamento e separação de interesses) e registrar as decisões locais de projeto.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Registro das decisões de projeto em `docs/projeto/decisoes-de-projeto.md` (contexto, decisão, justificativa e trade-offs) e análise de modularidade/responsabilidades.
- O que foi apenas atualizado: Separação entre interface, serviço de classificação e estado em memória no código.
- Por que as alteracoes foram necessarias: Evitar código monolítico e justificar tecnicamente as escolhas locais antes da aplicação de padrões de projeto.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #9 | Documentar decisões de projeto em `docs/projeto/decisoes-de-projeto.md` | Henrique Silva / Otávio Augusto | Decisões técnicas registradas com justificativas e trade-offs | Concluído |
| #10 | Decompor responsabilidades e melhorar coesão/acoplamento em `src/index.html` | Henrique Silva / Otávio Augusto | Separação entre eventos DOM, cálculo de tabela e estado em memória | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/projeto/decisoes-de-projeto.md`
- Conteudo produzido: Decisões sobre aplicação client-side em HTML/CSS/JS, separação de responsabilidades, cálculo de pontuação e armazenamento em memória.
- Relacao com o conteudo da disciplina: Princípios de projeto, coesão, acoplamento, modularidade e decisões locais de solução.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `docs/modelagem/modelagem.md` | Ajustes de estrutura/fluxos conforme decisões de projeto | Refletir a organização modular adotada | [Inserir hash do commit] |

## 7. Incremento da aplicacao web
Reorganização do script em `src/index.html` separando tratamento de formulários/DOM da lógica de processamento da tabela.

## 8. Evidencias no GitHub e Rastreabilidade
| Item | Issue / Requisito | Artefato ou Codigo |
|------|-------------------|--------------------|
| Decisões de projeto | #9 | `docs/projeto/decisoes-de-projeto.md` |
| Separação de responsabilidades | #10, `RF-04` | `src/index.html` |
