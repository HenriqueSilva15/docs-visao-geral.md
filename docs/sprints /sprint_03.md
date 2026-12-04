# Sprint 03

## 1. Identificacao
- Numero: 03
- Periodo: 15/09/2026 a 28/09/2026
- Data limite: 28/09/2026
- Tag da entrega: sprint-03
- Link da tag: [Inserir URL da tag sprint-03 no GitHub]
- Link do GitHub Project: [Inserir URL do GitHub Project]
- Link da aplicacao publicada, quando houver: N/A (`src/index.html`)

## 2. Objetivo especifico da sprint
Representar a estrutura e o comportamento do sistema de gestão de torneios por meio de modelos coerentes com os requisitos priorizados e documentar o vínculo entre requisitos e modelos.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Documentação de modelagem em `docs/modelagem/modelagem.md` (entidades/estrutura e fluxos comportamentais) e pasta `docs/modelagem/imagens/`.
- O que foi apenas atualizado: Vínculo entre requisitos (`RF-01` a `RF-05`) e elementos do modelo.
- Por que as alteracoes foram necessarias: Formalizar como as entidades e fluxos do domínio se conectam antes das decisões de projeto.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #7 | Elaborar modelo estrutural e comportamental em `docs/modelagem/modelagem.md` | Henrique Silva / Otávio Augusto | Entidades (`Equipe`, `Partida`, serviço e estratégia) e fluxos principais descritos | Concluído |
| #8 | Vincular requisitos (`RF-01` a `RF-05`) aos modelos e organizar imagens | Henrique Silva / Otávio Augusto | Rastreabilidade entre requisitos e modelos registrada em `docs/modelagem/modelagem.md` | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/modelagem/modelagem.md`
- Conteudo produzido: Descrição das entidades do domínio, fluxos de cadastro e recálculo da tabela e espaço para diagramas em `docs/modelagem/imagens/`.
- Relacao com o conteudo da disciplina: Modelagem estrutural e comportamental e rastreabilidade de requisitos.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `docs/requisitos/requisitos.md` | Alinhamento com os modelos e fluxos descritos | Manter consistência entre especificação e modelagem | [Inserir hash do commit] |

## 7. Incremento da aplicacao web
Refinamento da lógica de manipulação de `equipes` e `partidas` e atualização da tabela em `src/index.html`.

## 8. Evidencias no GitHub e Rastreabilidade
| Item | Issue / Requisito | Artefato ou Codigo |
|------|-------------------|--------------------|
| Modelagem do sistema | #7, #8 | `docs/modelagem/modelagem.md`, `docs/modelagem/imagens/` |
| Fluxos `RF-01`–`RF-05` | #7 | `src/index.html` |
