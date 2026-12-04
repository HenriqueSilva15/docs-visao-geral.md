# Sprint 02

## 1. Identificacao
- Numero: 02
- Periodo: 25/08/2026 a 14/09/2026
- Data limite: 14/09/2026
- Tag da entrega: sprint-02
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/sprint-02
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: N/A (execução local via `src/index.html`)

## 2. Objetivo especifico da sprint
Especificar os requisitos funcionais (`RF-01` a `RF-05`) e requisitos não funcionais, definir atores, histórias de usuário, critérios de aceitação e escopo excluído, além de construir a estrutura/protótipo funcional inicial da aplicação web.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Documento de requisitos em `docs/requisitos/requisitos.md`, identificação de atores, critérios de aceitação, exclusões de escopo e estrutura dos fluxos da aplicação em `src/index.html`.
- O que foi apenas atualizado: `docs/backlog-produto.md` com o direcionamento da Sprint 2 e `README.md`.
- Por que as alteracoes foram necessarias: Traduzir a visão do produto em requisitos verificáveis e orientar o desenvolvimento da interface e das funcionalidades centrais.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #4 | Especificar `RF-01` a `RF-05` e requisitos não funcionais em `docs/requisitos/requisitos.md` | Henrique Silva e João Paulo | Requisitos numerados, priorizados e verificáveis com critérios de aceitação | Concluído |
| #5 | Definir atores, histórias de usuário e fora de escopo | Henrique Silva e João Paulo | Papéis de usuário, histórias vinculadas e itens excluídos documentados | Concluído |
| #6 | Estruturar protótipo/fluxos básicos da aplicação web em `src/index.html` | Henrique Silva e João Paulo | Formulários de equipe/partida e áreas de tabela de classificação e jogos criadas | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/requisitos/requisitos.md`
- Conteudo produzido: Atores, requisitos funcionais (`RF-01` a `RF-05`), requisitos não funcionais, histórias de usuário, critérios de aceitação e limites de escopo.
- Relacao com o conteudo da disciplina: Engenharia de requisitos, refinamento do backlog e critérios verificáveis de aceitação.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `docs/backlog-produto.md` | Inclusão da priorização focada em `RF-01` a `RF-05` e estrutura básica web | Registrar o foco operacional da Sprint 2 | Commit de atualização de `docs/backlog-produto.md` em `main` |
| `README.md` | Atualização do resumo das funcionalidades e links de documentação | Manter referência atualizada para `docs/requisitos/requisitos.md` | Commit de atualização do `README.md` em `main` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Estrutura da aplicação em `src/index.html` com formulários para cadastro de equipes (`RF-01`), registro de partidas/placares (`RF-02`/`RF-03`) e visualização de tabela e jogos (`RF-04`/`RF-05`).
- Como executar: Abrir `src/index.html` em um navegador web.
- Requisitos relacionados: `RF-01`, `RF-02`, `RF-03`, `RF-04` e `RF-05`.
- Evidencia visual ou link: `src/index.html` e `docs/requisitos/requisitos.md`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Requisitos `RF-01`–`RF-05` | #4, #5 | `docs/requisitos/requisitos.md` | Commit de criação/atualização de `docs/requisitos/requisitos.md` |
| Protótipo e estrutura web | #6, `RF-01`–`RF-05` | `src/index.html` | Commit da estrutura da aplicação em `src/index.html` |

## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #4, #5, #6 — Redação dos requisitos e estruturação de `src/index.html` | Commits no branch `main` referentes a requisitos e interface |
| João Paulo | #4, #5, #6 — Revisão dos critérios de aceitação e validação dos fluxos | Participação na definição de escopo e conferência da entrega |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 31/08/2026 | Henrique Silva e João Paulo | Consolidar o escopo em cinco requisitos funcionais centrais (`RF-01` a `RF-05`) | Escrever `docs/requisitos/requisitos.md` e montar a estrutura HTML/CSS/JS |
| 12/09/2026 | Henrique Silva e João Paulo | Manter persistência fora do escopo inicial para focar na lógica de torneio | Avançar para a modelagem estrutural e comportamental na Sprint 3 |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 31/08/2026 | Henrique Silva e Otávio Augusto | Consolidar o escopo em cinco requisitos funcionais centrais (`RF-01` a `RF-05`) | Escrever `docs/requisitos/requisitos.md` e montar a estrutura HTML/CSS/JS |
| 12/09/2026 | Henrique Silva e Otávio Augusto | Manter persistência fora do escopo inicial para focar na lógica de torneio | Avançar para a modelagem estrutural e comportamental na Sprint 3 |

## 11. Revisao do incremento
- O que foi concluido: Especificação de `RF-01` a `RF-05` e requisitos não funcionais, critérios de aceitação e estrutura inicial da aplicação web.
- O que nao foi concluido: Modelagem formal de classes/fluxos e regras refinadas de pontuação/desempate, previstas para as próximas sprints.
- Demonstracao realizada: Navegação pelos formulários de equipe e partida e exibição da tabela/lista de jogos em `src/index.html`.
- Feedback recebido: Necessidade de modelar claramente as entidades e os fluxos de atualização da tabela.
- Ajustes necessarios: Elaborar `docs/modelagem/modelagem.md` conectando os requisitos aos elementos do modelo.

## 12. Dificuldades e riscos
Garantir que os critérios de aceitação sejam objetivos e que a interface cubra todos os campos necessários para o cálculo de partidas e classificação.

## 13. Pendencias para a proxima sprint
Criar `docs/modelagem/modelagem.md` (e organizar `docs/modelagem/imagens/`) relacionando `RF-01` a `RF-05` às entidades e fluxos do sistema.

## 14. Checklist da entrega
- [x] Artefato central presente
- [x] Backlog e quadro atualizados
- [x] Incremento executavel ou demonstravel
- [x] Links para Issues e commits
- [x] Evidencias de todos os integrantes
- [x] Documentacao anterior atualizada
