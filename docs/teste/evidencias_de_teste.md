# Evidências de Testes e Validação Final — Gestão de Torneios Esportivos Amadores

## 1. Resumo da Execução dos Testes
- **Ambiente de execução:** Navegador web executando `src/index.html`.
- **Total de casos planejados:** 6 (`CT-01` a `CT-06`)
- **Aprovados:** [Preencher quantidade, ex.: 6]
- **Reprovados:** [Preencher quantidade, ex.: 0]
- **Não executados:** [Preencher quantidade, ex.: 0]

## 2. Resultados por Caso de Teste

| ID | Requisito | Status | Evidência / Observação |
| :--- | :--- | :--- | :--- |
| `CT-01` | `RF-01` | [Aprovado / Pendente] | Cadastro de equipe válido exibido na tabela e nos campos de seleção de partida. |
| `CT-02` | `RF-01` | [Aprovado / Pendente] | Validação impediu nome vazio ou duplicado. |
| `CT-03` | `RF-02` / `RF-03` | [Aprovado / Pendente] | Seleção de equipes iguais bloqueada no envio da partida. |
| `CT-04` | `RF-02` / `RF-03` / `RF-04` | [Aprovado / Pendente] | Vitória atualizou pontuação (`3` pts), vitórias, gols pró/contra e saldo de gols. |
| `CT-05` | `RF-03` / `RF-04` | [Aprovado / Pendente] | Empate atribuiu `1` ponto a cada equipe e manteve saldo da partida zerado. |
| `CT-06` | `RF-04` / `RF-05` | [Aprovado / Pendente] | Tabela reordenada por pontos, saldo de gols e vitórias; lista de jogos atualizada. |

## 3. Defeitos Encontrados e Correções
- **Ajuste de seletor CSS no reset de estilos:** No código recebido (`src/index.html`), a regra de reset iniciou com `-` em vez de `*`, sendo corrigida para `* { box-sizing: border-box; ... }`.
- [Registrar aqui eventuais outros defeitos ou indicar que nenhum defeito crítico adicional foi identificado na validação final.]

## 4. Situação dos Requisitos na Versão Final
- **Atendidos:** `RF-01` a `RF-05` (cadastro de equipes, registro de partidas/placares, cálculo via padrão *Strategy* e exibição/ordenação da tabela e jogos realizados).
- **Parcialmente atendidos / Limitações conhecidas:** Persistência em memória (dados reiniciam ao recarregar a página, sem banco de dados ou `localStorage` nesta versão) e ausência de autenticação/separação de permissões por perfil.
- **Não atendidos / Trabalhos futuros:** Persistência em nuvem/banco de dados, múltiplos torneios simultâneos e outras modalidades esportivas além de pontos corridos no futebol.

## 5. Síntese das Sprints (Sprint 1 a Sprint 8)
- **Sprints 1–4:** Definição do problema, visão do produto, backlog no GitHub Projects, requisitos, modelagem e arquitetura inicial.
- **Sprints 5–6:** Aplicação do padrão comportamental *Strategy* (`PontosCorridosFutebolStrategy` e `TabelaClassificacaoService`) e consolidação estrutural[cite: 18, 19, 20, 21].
- **Sprints 7–8:** Planejamento e execução dos testes, correções finais, documentação consolidada e preparação da tag `versao-final`.
