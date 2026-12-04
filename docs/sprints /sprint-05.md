# Sprint 05

## 1. Identificacao
- Numero: 05
- Periodo: 13/10/2026 a 26/10/2026
- Data limite: 26/10/2026
- Tag da entrega: sprint-05
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/sprint-05
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: N/A (execução local via `src/index.html`)

## 2. Objetivo especifico da sprint
Identificar o problema concreto de variação de regras de cálculo de pontuação e classificação e aplicar o padrão comportamental **Strategy (GoF)** no código e na documentação.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Implementação de `PontosCorridosFutebolStrategy` e `TabelaClassificacaoService` em `src/index.html` e documentação do padrão em `docs/padroes/padroes-de-projeto.md`.
- O que foi apenas atualizado: Processamento da pontuação, saldo de gols e ordenação da tabela de classificação.
- Por que as alteracoes foram necessarias: Evitar lógica condicional rígida no cálculo de pontuação e facilitar a extensão para diferentes critérios ou modalidades.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #15 | Documentar e aplicar estratégia padrão (`Strategy`) | Henrique Silva e Otávio Augusto | Padrão *Strategy* implementado em `src/index.html` e documentado em `docs/padroes/padroes-de-projeto.md` | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/padroes/padroes-de-projeto.md`
- Conteudo produzido: Descrição do problema concreto, justificativa e estrutura do padrão comportamental *Strategy* (contexto, estratégia e participantes) e benefícios/limitações.
- Relacao com o conteudo da disciplina: Padrões de projeto GoF comportamentais aplicados a um problema real da aplicação.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `docs/projeto/decisoes-de-projeto.md` | Inclusão da decisão pelo padrão *Strategy* no cálculo de pontuação | Registrar a escolha de design adotada na Sprint 5 | Commit de atualização em `docs/projeto/decisoes-de-projeto.md` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Classes `PontosCorridosFutebolStrategy` e `TabelaClassificacaoService` em `src/index.html` calculando pontos (3 por vitória, 1 por empate), saldo de gols e ordenando por pontos, saldo de gols e vitórias.
- Como executar: Abrir `src/index.html` no navegador, cadastrar equipes e registrar vitórias, empates e derrotas para verificar o recálculo automático.
- Requisitos relacionados: `RF-04` e `RF-05`.
- Evidencia visual ou link: `src/index.html` e `docs/padroes/padroes-de-projeto.md`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Cálculo de classificação via Strategy | #15, `RF-04` | `src/index.html`, `docs/padroes/padroes-de-projeto.md` | Commit de criação de `docs/padroes/padroes-de-projeto.md` e implementação em `src/index.html` |

## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #15 — Implementação de `PontosCorridosFutebolStrategy` e `TabelaClassificacaoService` e redação do documento | Commits no branch `main` referentes à Sprint 5 e `padroes-de-projeto.md` |
| Otávio Augusto | #15 — Revisão das regras de pontuação/desempate e validação do padrão | Participação na revisão técnica e conferência do cálculo |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 15/10/2026 | Henrique Silva e Otávio Augusto | Adotar o padrão *Strategy* para desacoplar o cálculo de pontuação do serviço de tabela | Codificar as classes em `src/index.html` e preencher `docs/padroes/padroes-de-projeto.md` |
| 25/10/2026 | Henrique Silva e Otávio Augusto | Validar vitórias, empates e critérios de desempate na interface | Encerrar a Sprint 5 e iniciar a formalização arquitetural na Sprint 6 |

## 11. Revisao do incremento
- O que foi concluido: Implementação do padrão *Strategy* em `src/index.html` e documentação em `docs/padroes/padroes-de-projeto.md`.
- O que nao foi concluido: Documentação da arquitetura global em camadas e o plano detalhado de testes, previstos para as Sprints 6 e 7.
- Demonstracao realizada: Lançamento de partidas com diferentes resultados atualizando pontos, vitórias, empates, derrotas, GP, GC, SG e posição na tabela.
- Feedback recebido: O uso de *Strategy* deixa claro o ponto de extensão para futuras regras de pontuação.
- Ajustes necessarios: Documentar a arquitetura global da aplicação em `docs/arquitetura/arquitetura.md` na Sprint 6.

## 12. Dificuldades e riscos
Evitar duplicação ou divergência de nomes de classes/métodos entre o documento de padrões e a implementação no script.

## 13. Pendencias para a proxima sprint
Criar `docs/arquitetura/arquitetura.md` descrevendo a organização em camadas, responsabilidades, fluxo de comunicação e limitações.

## 14. Checklist da entrega
- [x] Artefato central presente
- [x] Backlog e quadro atualizados
- [x] Incremento executavel ou demonstravel
- [x] Links para Issues e commits
- [x] Evidencias de todos os integrantes
- [x] Documentacao anterior atualizada
