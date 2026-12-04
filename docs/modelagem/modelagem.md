# Modelagem do Sistema — Gestão de Torneios Esportivos Amadores

## 1. Visão Geral dos Modelos
A modelagem do sistema representa as entidades principais do domínio de torneios esportivos amadores (equipes, partidas e tabela de classificação) e o relacionamento entre elas e a lógica de pontuação.

## 2. Modelo Estrutural / Entidades do Domínio
- **Equipe (`equipes`):** Representa um time participante do torneio, identificado pelo seu nome único.
- **Partida (`partidas`):** Representa um confronto entre duas equipes distintas (`casa` e `visitante`) com seus respectivos placares (`golsCasa` e `golsVisitante`).
- **TabelaClassificacaoService:** Serviço responsável por consolidar as estatísticas de cada equipe a partir das partidas registradas e ordenar a classificação.
- **PontosCorridosFutebolStrategy:** Estratégia concreta do padrão *Strategy* que calcula a pontuação a partir de vitórias (3 pontos) e empates (1 ponto).

## 3. Fluxos Principais (Comportamento)
1. **Cadastro de equipe:** Recebe o nome da equipe, valida se não está vazio nem duplicado e atualiza a lista de equipes disponíveis para partidas e classificação.
2. **Registro de partida e recálculo:** Seleciona mandante e visitante diferentes, registra o placar final, atualiza jogos, vitórias, empates, derrotas, gols pró, gols contra e saldo de gols, e reordena a tabela de classificação.

## 4. Diagramas / Imagens
- Caso sejam adicionados diagramas ou capturas de tela em `docs/modelagem/imagens/`, referenciá-los aqui com caminhos relativos (ex.: `imagens/modelo-dominio.png`).
