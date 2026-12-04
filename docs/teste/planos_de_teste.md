# Plano de Testes — Gestão de Torneios Esportivos Amadores

## 1. Objetivo e Escopo
Validar o funcionamento da aplicação web (`src/index.html`) no que se refere ao cadastro de equipes, registro de partidas e placares, cálculo automático de pontuação/estatísticas via padrão **Strategy** (`PontosCorridosFutebolStrategy`) e atualização em tempo real da tabela de classificação e da lista de jogos.

## 2. Abordagem e Critérios
- **Testes funcionais / cenários de aceitação:** Verificação dos fluxos principais (`RF-01` a `RF-05`) e de condições inválidas (nome vazio ou equipe duplicada, seleção de mesma equipe para mandante e visitante, gols negativos).
- **Critério de aprovação:** Comportamento da interface e dos cálculos de pontuação, saldo de gols e ordenação conforme esperado sem erros no console do navegador.

## 3. Casos de Teste

| ID | Requisito | Cenário / Entrada | Resultado Esperado |
| :--- | :--- | :--- | :--- |
| `CT-01` | `RF-01` | Cadastrar equipe com nome válido (ex.: `Grêmio Esportivo UFLA`). | Equipe adicionada, disponível nos selects de partida e exibida na tabela com 0 pontos e 0 jogos. |
| `CT-02` | `RF-01` | Tentar cadastrar equipe com nome já existente ou vazio. | Bloqueio do cadastro e exibição de alerta/validação sem duplicar na tabela. |
| `CT-03` | `RF-02` / `RF-03` | Selecionar a mesma equipe como mandante e visitante e enviar. | Bloqueio do registro com aviso de que os times devem ser diferentes. |
| `CT-04` | `RF-02` / `RF-03` / `RF-04` | Registrar vitória do mandante (ex.: `2 x 1`). | Mandante soma 3 pontos, 1 vitória, 1 jogo, GP/GC e SG atualizados; visitante soma 0 pontos e 1 derrota. |
| `CT-05` | `RF-03` / `RF-04` | Registrar empate (ex.: `1 x 1`). | Ambas as equipes somam 1 ponto, 1 empate, 1 jogo e SG 0 na partida. |
| `CT-06` | `RF-04` / `RF-05` | Lançar múltiplas partidas com pontuações e saldos distintos. | Tabela reordenada automaticamente por pontos, depois saldo de gols e vitórias; jogos exibidos na lista. |
