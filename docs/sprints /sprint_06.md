# Sprint 06

## 1. Identificacao
- Numero: 06
- Periodo: 27/10/2026 a 09/11/2026
- Data limite: 09/11/2026
- Tag da entrega: sprint-06
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/sprint-06
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: N/A (execução local via `src/index.html`)

## 2. Objetivo especifico da sprint
Explicitar a organização global da aplicação em camadas lógicas, responsabilidades de cada camada, fluxo de comunicação, justificativa tecnológica, limitações conhecidas e instruções de execução.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Criação de `docs/arquitetura/arquitetura.md` formalizando a arquitetura cliente web em camadas lógicas (Apresentação, Domínio/Serviço e Estado em Memória).
- O que foi apenas atualizado: Instruções de execução e referências arquiteturais no `README.md`.
- Por que as alteracoes foram necessarias: Documentar a visão sistêmica e estrutural da aplicação além das decisões locais e do padrão *Strategy*.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #16 | Criar `docs/arquitetura/arquitetura.md` com camadas, fluxos e limitações | Henrique Silva e Otávio Augusto | Estilo arquitetural, camadas, fluxo de comunicação e limitações documentados | Concluído |
| #17 | Atualizar instruções de execução no `README.md` | Henrique Silva e Otávio Augusto | Passos claros para executar `src/index.html` no navegador | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/arquitetura/arquitetura.md`
- Conteudo produzido: Estilo arquitetural cliente web em camadas lógicas, tabela de camadas e responsabilidades, fluxo de comunicação e limitações conhecidas.
- Relacao com o conteudo da disciplina: Arquitetura de software, organização estrutural de sistemas, interfaces entre componentes e condições de execução.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `README.md` | Atualização das instruções de execução e link para `docs/arquitetura/arquitetura.md` | Facilitar a execução da aplicação e a consulta à arquitetura | Commit de atualização do `README.md` em `main` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Estrutura organizada em `src/index.html` mantendo separação lógica entre elementos de interface, serviço de classificação (`TabelaClassificacaoService` + estratégia) e estado em memória (`equipes`, `partidas`).
- Como executar: Abrir `src/index.html` em qualquer navegador web.
- Requisitos relacionados: `RF-01` a `RF-05`.
- Evidencia visual ou link: `src/index.html` e `docs/arquitetura/arquitetura.md`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Arquitetura em camadas | #16 | `docs/arquitetura/arquitetura.md` | Commit de criação de `docs/arquitetura/arquitetura.md` |
| Instruções de execução | #17, `RF-01`–`RF-05` | `README.md`, `src/index.html` | Commit de atualização do `README.md` |

## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #16, #17 — Redação de `docs/arquitetura/arquitetura.md` e atualização do `README.md` | Commits no branch `main` referentes à arquitetura e `README.md` |
| Otávio Augusto | #16, #17 — Revisão da descrição das camadas, fluxos e limitações | Participação na validação arquitetural e documental |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 30/10/2026 | Henrique Silva e Otávio Augusto | Formalizar a visão em camadas lógicas e registrar a volatilidade do estado em memória | Escrever `docs/arquitetura/arquitetura.md` e revisar o `README.md` |
| 08/11/2026 | Henrique Silva e Otávio Augusto | Definir os casos de teste funcionais e de validação para a Sprint 7 | Iniciar a elaboração do plano de testes |

## 11. Revisao do incremento
- O que foi concluido: Documentação arquitetural em `docs/arquitetura/arquitetura.md` e atualização do guia de execução no `README.md`.
- O que nao foi concluido: Casos de teste formais e evidências consolidadas de validação, previstas para as Sprints 7 e 8.
- Demonstracao realizada: Execução de `src/index.html` exibindo cadastro, lançamento de placares, lista de jogos e tabela de classificação.
- Feedback recebido: A limitação de persistência em memória está bem delimitada para a versão atual.
- Ajustes necessarios: Elaborar o plano de testes (`CT-01` a `CT-06`) e executar os cenários na Sprint 7.

## 12. Dificuldades e riscos
Garantir que a documentação arquitetural reflita fielmente a implementação atual sem prometer recursos não implementados (como persistência em banco de dados).

## 13. Pendencias para a proxima sprint
Elaborar o plano de testes (`CT-01` a `CT-06`) cobrindo `RF-01` a `RF-05` e iniciar a execução verificável dos testes.

## 14. Checklist da entrega
- [x] Artefato central presente
- [x] Backlog e quadro atualizados
- [x] Incremento executavel ou demonstravel
- [x] Links para Issues e commits
- [x] Evidencias de todos os integrantes
- [x] Documentacao anterior atualizada
