# Sprint 07

## 1. Identificacao
- Numero: 07
- Periodo: 10/11/2026 a 20/11/2026
- Data limite: 20/11/2026
- Tag da entrega: sprint-07
- Link da tag: [Inserir URL da tag sprint-07 no GitHub]
- Link do GitHub Project: [Inserir URL do GitHub Project]
- Link da aplicacao publicada, quando houver: N/A (`src/index.html`)

## 2. Objetivo especifico da sprint
Definir a estratégia e o plano de testes (`CT-01` a `CT-06`) cobrindo os requisitos funcionais e cenários de validação/exceção, e iniciar a execução verificável da aplicação.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Plano de testes com casos de teste, entradas e resultados esperados (`CT-01` a `CT-06`) vinculados aos requisitos `RF-01` a `RF-05`.
- O que foi apenas atualizado: Ajustes pontuais de validação na aplicação web durante a execução dos cenários.
- Por que as alteracoes foram necessarias: Verificar de forma estruturada o comportamento funcional e os critérios de aceitação da solução.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #18 | Definir plano e casos de teste (`CT-01` a `CT-06`) | Henrique Silva / Otávio Augusto | Casos de teste com cenário, entrada e resultado esperado cobrindo `RF-01` a `RF-05` | Concluído |
| #19 | Executar testes na aplicação (`src/index.html`) e registrar correções | Henrique Silva / Otávio Augusto | Cenários executados e ajustes aplicados (ex.: correção do reset CSS `*`) | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/teste/plano-de-testes.md` (ou caminho correspondente na pasta de testes)
- Conteudo produzido: Objetivo, abordagem, critérios de aprovação e tabela de casos de teste (`CT-01` a `CT-06`).
- Relacao com o conteudo da disciplina: Verificação e validação, planejamento e execução verificável de testes de software.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `src/index.html` | Ajuste no reset CSS (`*`) e verificação dos fluxos | Corrigir regra de estilo e validar comportamento da interface | [Inserir hash do commit] |

## 7. Incremento da aplicacao web
Aplicação em `src/index.html` validada nos fluxos de cadastro de equipe, bloqueio de duplicidade/mesmo time, registro de placar e recálculo da tabela.

## 8. Evidencias no GitHub e Rastreabilidade
| Item | Issue / Requisito | Artefato ou Codigo |
|------|-------------------|--------------------|
| Casos de teste `CT-01`–`CT-06` | #18, `RF-01`–`RF-05` | Plano de testes em `docs/teste/` |
| Validação e ajuste CSS | #19 | `src/index.html` |
