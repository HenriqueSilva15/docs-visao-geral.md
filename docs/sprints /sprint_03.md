# Sprint 03

## 1. Identificacao
- Numero: 03
- Periodo: 15/09/2026 a 28/09/2026
- Data limite: 28/09/2026
- Tag da entrega: sprint-03
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/sprint-03
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: N/A (execução local via `src/index.html`)

## 2. Objetivo especifico da sprint
Representar a estrutura e o comportamento do sistema de gestão de torneios por meio de modelos coerentes com os requisitos `RF-01` a `RF-05` e explicitar o vínculo entre requisitos e modelos.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Criação de `docs/modelagem/modelagem.md` com descrição das entidades do domínio, fluxos comportamentais e espaço para imagens/diagramas em `docs/modelagem/imagens/`.
- O que foi apenas atualizado: Alinhamento dos fluxos de `src/index.html` com as entidades e regras descritas no modelo.
- Por que as alteracoes foram necessarias: Dar visibilidade estrutural e comportamental à solução antes de tomar decisões de projeto e aplicar padrões.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #7 | Criar `docs/modelagem/modelagem.md` com entidades e fluxos | Henrique Silva e Otávio Augusto | Entidades (`Equipe`, `Partida`, serviço e estratégia) e fluxos documentados | Concluído |
| #8 | Relacionar `RF-01` a `RF-05` aos modelos e preparar `docs/modelagem/imagens/` | Henrique Silva e Otávio Augusto | Correspondência entre requisitos e modelos registrada e pasta de imagens criada | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/modelagem/modelagem.md`
- Conteudo produzido: Entidades do domínio, fluxos de cadastro de equipe e registro de partida/recálculo da tabela e referência a diagramas em `docs/modelagem/imagens/`.
- Relacao com o conteudo da disciplina: Modelagem estrutural e comportamental de software e rastreabilidade entre requisitos e modelos.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `docs/requisitos/requisitos.md` | Revisão de clareza nos fluxos de cadastro e lançamento de placar | Manter coerência com os fluxos modelados na Sprint 3 | Commit de revisão em `docs/requisitos/requisitos.md` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Evolução das estruturas de dados (`equipes` e `partidas`) e funções de atualização da tabela e lista de jogos em `src/index.html`.
- Como executar: Abrir `src/index.html` no navegador, cadastrar equipes e registrar partidas com placares.
- Requisitos relacionados: `RF-01` a `RF-05`.
- Evidencia visual ou link: `src/index.html` e `docs/modelagem/modelagem.md`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Entidades e fluxos | #7, `RF-01`–`RF-05` | `docs/modelagem/modelagem.md` | Commit de criação/atualização de `docs/modelagem/modelagem.md` |
| Vínculo e imagens | #8 | `docs/modelagem/imagens/`, `src/index.html` | Estrutura da pasta e implementação correspondente em `src/index.html` |

## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #7, #8 — Elaboração da modelagem e alinhamento com `src/index.html` | Commits no branch `main` referentes a `docs/modelagem/modelagem.md` |
| Otávio Augusto | #7, #8 — Revisão dos fluxos de domínio e rastreabilidade com requisitos | Participação na validação do modelo e da documentação |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 17/09/2026 | Henrique Silva e Otávio Augusto | Representar equipes, partidas, serviço de classificação e estratégia no modelo | Redigir `docs/modelagem/modelagem.md` e criar `docs/modelagem/imagens/` |
| 26/09/2026 | Henrique Silva e Otávio Augusto | Conferir aderência entre o modelo e o código em `src/index.html` | Preparar a documentação de decisões de projeto para a Sprint 4 |

## 11. Revisao do incremento
- O que foi concluido: Documentação de modelagem em `docs/modelagem/modelagem.md`, diretório `docs/modelagem/imagens/` e correspondência com `src/index.html`.
- O que nao foi concluido: Registro formal das decisões de projeto e encapsulamento completo do cálculo por padrão *Strategy*, tratados nas Sprints 4 e 5.
- Demonstracao realizada: Cadastro de equipes e registro de partidas refletindo na tabela de classificação em `src/index.html`.
- Feedback recebido: Necessidade de formalizar decisões locais de projeto e separar melhor as responsabilidades do script.
- Ajustes necessarios: Documentar decisões de projeto e refatorar a decomposição interna na Sprint 4.

## 12. Dificuldades e riscos
Manter o modelo textual/diagramático alinhado ao código à medida que novas regras de pontuação e ordenação são incorporadas.

## 13. Pendencias para a proxima sprint
Criar `docs/projeto/decisoes-de-projeto.md` e aplicar decomposição clara de responsabilidades no código.

## 14. Checklist da entrega
- [x] Artefato central presente
- [x] Backlog e quadro atualizados
- [x] Incremento executavel ou demonstravel
- [x] Links para Issues e commits
- [x] Evidencias de todos os integrantes
- [x] Documentacao anterior atualizada
