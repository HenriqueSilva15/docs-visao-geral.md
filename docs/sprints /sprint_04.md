# Sprint 04

## 1. Identificacao
- Numero: 04
- Periodo: 29/09/2026 a 13/10/2026
- Data limite: 13/10/2026
- Tag da entrega: sprint-04
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/sprint-04
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: N/A (execução local via `src/index.html`)

## 2. Objetivo especifico da sprint
Organizar internamente a solução com base em princípios de responsabilidade, modularidade, coesão e baixo acoplamento, e documentar as decisões locais de projeto com justificativas e trade-offs.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Criação de `docs/projeto/decisoes-de-projeto.md` registrando decisões técnicas, justificativas e trade-offs, além da separação de responsabilidades no script da aplicação.
- O que foi apenas atualizado: Organização interna do código em `src/index.html` e alinhamento com `docs/modelagem/modelagem.md`.
- Por que as alteracoes foram necessarias: Evitar concentração excessiva de lógica na manipulação de eventos da interface e preparar o código para padrões de projeto.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #9 | Criar `docs/projeto/decisoes-de-projeto.md` com decisões e trade-offs | Henrique Silva e Otávio Augusto | Decisões de projeto registradas com contexto, justificativa e consequências | Concluído |
| #10 | Separar responsabilidades de interface, lógica de classificação e estado em `src/index.html` | Henrique Silva e Otávio Augusto | Funções de atualização da UI separadas do processamento de estatísticas | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/projeto/decisoes-de-projeto.md`
- Conteudo produzido: Decisões sobre aplicação client-side em HTML/CSS/JS, separação de responsabilidades, cálculo de pontuação e armazenamento em memória.
- Relacao com o conteudo da disciplina: Princípios de projeto, coesão, acoplamento, modularidade e documentação de decisões técnicas.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `docs/modelagem/modelagem.md` | Alinhamento das entidades e fluxos com a divisão modular adotada | Refletir a organização interna definida nas decisões de projeto | Commit de atualização em `docs/modelagem/modelagem.md` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Separação entre manipuladores de eventos (`formEquipe`, `formPartida`), funções de renderização (`atualizarTabela`, `atualizarListaJogos`) e processamento de dados em `src/index.html`.
- Como executar: Abrir `src/index.html` no navegador e testar o cadastro e o lançamento de placares.
- Requisitos relacionados: `RF-01` a `RF-05`.
- Evidencia visual ou link: `src/index.html` e `docs/projeto/decisoes-de-projeto.md`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Decisões de projeto | #9 | `docs/projeto/decisoes-de-projeto.md` | Commit de criação de `docs/projeto/decisoes-de-projeto.md` |
| Decomposição e coesão | #10, `RF-04` | `src/index.html` | Commits de refatoração do script em `src/index.html` |

## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #9, #10 — Redação das decisões de projeto e refatoração do script | Commits no branch `main` referentes a `docs/projeto/` e `src/index.html` |
| Otávio Augusto | #9, #10 — Análise de trade-offs, coesão/acoplamento e revisão | Participação na discussão das decisões e conferência da entrega |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 03/10/2026 | Henrique Silva e Otávio Augusto | Manter HTML/CSS/JS puro sem backend nesta versão e separar UI do cálculo | Escrever `docs/projeto/decisoes-de-projeto.md` e refatorar funções em `src/index.html` |
| 11/10/2026 | Henrique Silva e Otávio Augusto | Encapsular o cálculo de pontuação em estratégia dedicada na próxima sprint | Avançar para a Sprint 5 com foco no padrão *Strategy* |

## 11. Revisao do incremento
- O que foi concluido: Registro das decisões de projeto em `docs/projeto/decisoes-de-projeto.md` e separação de responsabilidades no código.
- O que nao foi concluido: Encapsulamento formal da regra de pontuação no padrão *Strategy*, programado para a Sprint 5.
- Demonstracao realizada: Execução de `src/index.html` com cadastro de times, lançamento de partidas e atualização da classificação.
- Feedback recebido: Boa separação inicial, mas o cálculo de pontos merecia abstração específica para facilitar extensão.
- Ajustes necessarios: Implementar e documentar o padrão *Strategy* na Sprint 5.

## 12. Dificuldades e riscos
Manter a clareza de responsabilidades dentro de um único arquivo `src/index.html` sem misturar regras de cálculo com manipulação direta do DOM.

## 13. Pendencias para a proxima sprint
Implementar o padrão *Strategy* (`PontosCorridosFutebolStrategy` e `TabelaClassificacaoService`) e documentá-lo em `docs/padroes/padroes-de-projeto.md`.

## 14. Checklist da entrega
- [x] Artefato central presente
- [x] Backlog e quadro atualizados
- [x] Incremento executavel ou demonstravel
- [x] Links para Issues e commits
- [x] Evidencias de todos os integrantes
- [x] Documentacao anterior atualizada
