# Sprint 08

## 1. Identificacao
- Numero: 08
- Periodo: 21/11/2026 a 30/11/2026
- Data limite: 30/11/2026
- Tag da entrega: versao-final
- Link da tag: https://github.com/HenriqueSilva15/docs-visao-geral.md/releases/tag/versao-final
- Link do GitHub Project: https://github.com/HenriqueSilva15/docs-visao-geral.md/projects
- Link da aplicacao publicada, quando houver: Execução local em `src/index.html` (repositório `https://github.com/HenriqueSilva15/docs-visao-geral.md`)

## 2. Objetivo especifico da sprint
Consolidar a aplicação e a documentação do repositório, registrar as evidências finais de testes e o uso de IA (`NotebookLM` e `Gemini`), organizar os slides em `docs/apresentacao/` e preparar a versão final demonstrável.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Evidências de testes, registro de uso de IA (`NotebookLM` com fontes do Campus Virtual e `Gemini`), autoavaliação em `rubrica/autoavaliacao-entregas.md`, slides em `docs/apresentacao/` e arquivos de sprints consolidados.
- O que foi apenas atualizado: `README.md`, `docs/backlog-produto.md` e documentos de apoio para alinhamento à entrega final.
- Por que as alteracoes foram necessarias: Concluir a validação, a transparência documental e a coerência do repositório para a entrega e apresentação final.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #20 | Registrar evidências de testes e uso de IA (`NotebookLM` + `Gemini`) | Henrique Silva e João Paulo | Resultados dos testes, limitações, síntese das sprints e uso de IA documentados | Concluído |
| #21 | Atualizar `README.md`, autoavaliação e slides em `docs/apresentacao/` | Henrique Silva e João Paulo | Links no `README.md`, PDF em `docs/apresentacao/` e `rubrica/autoavaliacao-entregas.md` prontos | Concluído |
| #22 | Inserir link do vídeo no YouTube e gerar tag `versao-final` | Henrique Silva e João Paulo | Link público ou não listado do vídeo (até 10 min) no `README.md` e tag `versao-final` criada | Em andamento |
## 5. Artefato central da disciplina
- Arquivo: Evidências de testes, `docs/uso_de_IA.md` e `rubrica/autoavaliacao-entregas.md`
- Conteudo produzido: Consolidação dos resultados de teste, defeitos/correções, situação dos requisitos, limitações conhecidas, síntese das sprints, declaração do uso do NotebookLM e Gemini e autoavaliação.
- Relacao com o conteudo da disciplina: Validação final, estabilização, transparência no uso de IA, rastreabilidade e fechamento técnico.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `README.md` | Atualização dos links de documentação, execução, slides, vídeo e tag `versao-final` | Refletir a estrutura final do repositório e os itens obrigatórios da entrega | Commit de atualização do `README.md` em `main` |
| `docs/backlog-produto.md` | Consolidação do estado do backlog e síntese das sprints | Registrar o fechamento do backlog na entrega final | Commit de atualização de `docs/backlog-produto.md` em `main` |
| `rubrica/autoavaliacao-entregas.md` | Criação e preenchimento da autoavaliação das entregas | Documentar a situação das dimensões avaliadas e pendências conhecidas | Commit de criação de `rubrica/autoavaliacao-entregas.md` em `main` |

## 7. Incremento da aplicacao web
- Funcionalidades ou estruturas criadas: Versão final de `src/index.html` com cadastro de equipes (`RF-01`), registro de partidas e placares (`RF-02`/`RF-03`), padrão *Strategy* (`PontosCorridosFutebolStrategy` e `TabelaClassificacaoService` — `RF-04`) e exibição em tempo real da tabela e lista de jogos (`RF-05`).
- Como executar: Abrir `src/index.html` em qualquer navegador web moderno e testar os fluxos de cadastro, partida e classificação.
- Requisitos relacionados: `RF-01` a `RF-05`.
- Evidencia visual ou link: `src/index.html` e `https://github.com/HenriqueSilva15/docs-visao-geral.md`.

## 8. Rastreabilidade
| Item | Issue/Requisito | Artefato ou codigo | Commit/Teste/Evidencia |
|------|------------------|--------------------|------------------------|
| Evidências de testes | #20, `RF-01`–`RF-05` | `docs/teste/evidencias_de_teste.md` | Commit de evidências de testes em `main` |
| Uso de IA | #20 | `docs/uso_de_IA.md` | Commit de `docs/uso_de_IA.md` em `main` |
| Slides e autoavaliação | #21 | `docs/apresentacao/`, `rubrica/autoavaliacao-entregas.md` | PDF na pasta `docs/apresentacao/` e commit em `rubrica/` |
| Entrega final | #22 | `README.md`, `src/index.html` | Commit no branch `main` e tag `versao-final` |

## 9. Evidencias de colaboracao
## 9. Evidencias de colaboracao
| Integrante | Issues/atividades | Commits ou PRs relevantes |
|------------|-------------------|---------------------------|
| Henrique Silva | #20, #21, #22 — Consolidação da documentação, código, sprints e preparação da entrega | Commits no branch `main` do repositório `HenriqueSilva15/docs-visao-geral.md` |
| João Paulo | #20, #21, #22 — Revisão final da documentação, testes, uso de IA e apoio na entrega | Participação na revisão técnica e conferência da entrega final |

## 10. Reunioes e acompanhamento
| Data | Participantes | Decisoes | Encaminhamentos |
|------|---------------|----------|-----------------|
| 22/11/2026 | Henrique Silva e João Paulo | Consolidar evidências de testes, registrar uso do NotebookLM e Gemini e organizar os slides em `docs/apresentacao/` | Redigir documentos finais, atualizar `README.md` e `rubrica/autoavaliacao-entregas.md` |
| 29/11/2026 | Henrique Silva e João Paulo | Revisar os arquivos de `docs/sprints/` e preparar o encerramento do repositório | Gravar o vídeo de apresentação (até 10 min), inserir o link no `README.md` e criar a tag `versao-final` |
