# Sprint 07

## 1. Identificacao
- Numero: 07
- Periodo: 10/11/2026 a 20/11/2026
- Data limite: 20/11/2026
- Tag da entrega: sprint-07
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/sprint-07
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: N/A (execução local via `src/index.html`)

## 2. Objetivo especifico da sprint
Planejar os casos de teste (`CT-01` a `CT-06`) vinculados aos requisitos `RF-01` a `RF-05` e iniciar a execução verificável da aplicação web, aplicando correções pontuais identificadas.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Criação do plano de testes com casos de teste (`CT-01` a `CT-06`), entradas e resultados esperados, além da execução inicial dos cenários na aplicação.
- O que foi apenas atualizado: Correção do seletor de reset CSS (`*`) em `src/index.html` e refinamento das validações durante os testes.
- Por que as alteracoes foram necessarias: Verificar de forma objetiva os fluxos e exceções do sistema e corrigir falhas encontradas na execução.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #18 | Elaborar plano e casos de teste (`CT-01` a `CT-06`) para `RF-01` a `RF-05` | Henrique Silva e Otávio Augusto | Tabela de casos de teste com requisito, cenário/entrada e resultado esperado | Concluído |
| #19 | Executar testes em `src/index.html` e aplicar correções necessárias | Henrique Silva e Otávio Augusto | Cenários testados e ajuste do reset CSS (`*`) aplicado em `src/index.html` | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/teste/plano-de-testes.md`
- Conteudo produzido: Objetivo, escopo, abordagem, critérios de aprovação e casos de teste `CT-01` a `CT-06` para cadastro, validações, vitórias, empates e ordenação.
- Relacao com o conteudo da disciplina: Verificação e validação, planejamento de testes e critérios verificáveis de aceitação.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `src/index.html` | Correção do reset CSS de `-` para `*` e validação dos fluxos | Garantir aplicação correta dos estilos e confirmar comportamento dos formulários/tabela | Commit de ajuste em `src/index.html` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Aplicação `src/index.html` com estilo reset corrigido (`*`) e fluxos verificados de cadastro de equipe, bloqueio de duplicidade/mesmo time, registro de placar e atualização da tabela.
- Como executar: Abrir `src/index.html` no navegador e executar os cenários `CT-01` a `CT-06`.
- Requisitos relacionados: `RF-01`, `RF-02`, `RF-03`, `RF-04` e `RF-05`.
- Evidencia visual ou link: `src/index.html` e plano de testes em `docs/teste/`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Plano de testes `CT-01`–`CT-06` | #18, `RF-01`–`RF-05` | `docs/teste/plano-de-testes.md` | Commit do plano de testes em `docs/teste/` |
| Execução e ajuste CSS | #19 | `src/index.html` | Commit de correção do reset CSS em `src/index.html` |

## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #18, #19 — Elaboração dos casos de teste e correção em `src/index.html` | Commits no branch `main` referentes aos testes e `src/index.html` |
| Otávio Augusto | #18, #19 — Execução de cenários de teste e conferência dos resultados esperados | Participação nos testes e validação do comportamento |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 12/11/2026 | Henrique Silva e Otávio Augusto | Cobrir casos válidos e inválidos (duplicidade e mesmo time) em `CT-01` a `CT-06` | Redigir o plano de testes e rodar os cenários no navegador |
| 19/11/2026 | Henrique Silva e Otávio Augusto | Consolidar os resultados finais e registrar o uso de IA na Sprint 8 | Preparar `evidencias_de_teste.md` e `uso_de_IA.md` |

## 11. Revisao do incremento
- O que foi concluido: Planejamento dos casos de teste (`CT-01` a `CT-06`), execução inicial e ajuste do reset CSS em `src/index.html`.
- O que nao foi concluido: Consolidação formal das evidências finais, registro de uso de IA, autoavaliação, slides em `docs/apresentacao/` e fechamento final (`versao-final`).
- Demonstracao realizada: Execução dos cenários de cadastro, empate, vitória e ordenação da tabela em `src/index.html`.
- Feedback recebido: Os fluxos principais funcionam conforme esperado após o ajuste de estilo.
- Ajustes necessarios: Consolidar as evidências de testes e fechar a documentação e a entrega final na Sprint 8.

## 12. Dificuldades e riscos
Garantir que os resultados dos testes sejam registrados com clareza e sem afirmações genéricas sem evidência.

## 13. Pendencias para a proxima sprint
Consolidar `evidencias_de_teste.md`, `uso_de_IA.md`, `rubrica/autoavaliacao-entregas.md`, slides em `docs/apresentacao/`, vídeo no YouTube e a tag `versao-final`.

## 14. Checklist da entrega
- [x] Artefato central presente
- [x] Backlog e quadro atualizados
- [x] Incremento executavel ou demonstravel
- [x] Links para Issues e commits
- [x] Evidencias de todos os integrantes
- [x] Documentacao anterior atualizada
