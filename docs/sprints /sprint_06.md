# Sprint 06

## 1. Identificacao
- Numero: 06
- Periodo: 27/10/2026 a 09/11/2026
- Data limite: 09/11/2026
- Tag da entrega: sprint-06
- Link da tag: [Inserir URL da tag sprint-06 no GitHub]
- Link do GitHub Project: [Inserir URL do GitHub Project]
- Link da aplicacao publicada, quando houver: N/A (`src/index.html`)

## 2. Objetivo especifico da sprint
Explicitar a organização global da aplicação em camadas lógicas, responsabilidades, fluxo de comunicação, justificativa tecnológica, limitações conhecidas e instruções de execução.

## 3. Diferenca em relacao a sprint anterior
- O que e novo nesta sprint: Documento de arquitetura em `docs/arquitetura/arquitetura.md` apresentando a visão sistêmica/em camadas da aplicação client-side.
- O que foi apenas atualizado: Instruções de execução e links arquiteturais no `README.md`.
- Por que as alteracoes foram necessarias: Formalizar a visão arquitetural global da solução além das decisões locais e do padrão *Strategy*.

## 4. Sprint Backlog
| Issue | Item | Responsavel | Criterio de aceitacao | Estado |
|------|------|-------------|-----------------------|--------|
| #16 | Elaborar documentação arquitetural em `docs/arquitetura/arquitetura.md` | Henrique Silva / Otávio Augusto | Estilo arquitetural, camadas, fluxo de comunicação e limitações documentados | Concluído |
| #17 | Atualizar instruções de execução no `README.md` | Henrique Silva / Otávio Augusto | Passos claros para abrir e utilizar `src/index.html` no navegador | Concluído |

## 5. Artefato central da disciplina
- Arquivo: `docs/arquitetura/arquitetura.md`
- Conteudo produzido: Estilo arquitetural cliente web em camadas lógicas (Apresentação, Domínio/Serviço e Estado em Memória), fluxos e limitações conhecidas.
- Relacao com o conteudo da disciplina: Arquitetura de software, organização global de componentes, responsabilidades e execução.

## 6. Artefatos anteriores atualizados
| Arquivo | Alteracao | Motivo | Commit |
|---------|-----------|--------|--------|
| `README.md` | Atualização das instruções de execução e referência à arquitetura | Manter guia de uso coerente com a estrutura do projeto | [Inserir hash do commit] |

## 7. Incremento da aplicacao web
Manutenção da estrutura em `src/index.html` com painel administrativo (`RF-01` a `RF-03`) e painel público (`RF-04` e `RF-05`) em funcionamento no navegador.

## 8. Evidencias no GitHub e Rastreabilidade
| Item | Issue / Requisito | Artefato ou Codigo |
|------|-------------------|--------------------|
| Arquitetura do sistema | #16 | `docs/arquitetura/arquitetura.md` |
| Execução e camadas | #17, `RF-01`–`RF-05` | `README.md`, `src/index.html` |
