# Arquitetura do Sistema — Gestão de Torneios Esportivos Amadores

## 1. Estilo Arquitetural
A aplicação adota uma **Arquitetura Cliente Web (Single-Page / Client-Side)** organizada em **Camadas Lógicas (Layered Architecture)** dentro de um módulo autocontido (`src/index.html`). Esse estilo foi escolhido por eliminar a necessidade de infraestrutura de servidor dedicada, permitir execução imediata em qualquer navegador moderno e separar claramente a interface visual das regras de negócio de classificação.

## 2. Visão Geral das Camadas e Componentes
A estrutura lógica do sistema divide-se em três camadas principais:

| Camada | Componentes / Elementos | Responsabilidades |
| :--- | :--- | :--- |
| **Apresentação (View / UI)** | Formulários (`#form-equipe`, `#form-partida`), Tabela Pública (`#tabela-corpo`), Lista de Jogos (`#lista-jogos`) e Manipuladores de Eventos DOM | Capturar entradas do organizador (RF-01 a RF-03), validar preenchimentos básicos na interface e renderizar em tempo real a classificação e o histórico de partidas (RF-04 e RF-05). |
| **Domínio / Serviço (Business Logic)** | `TabelaClassificacaoService` e estratégia `PontosCorridosFutebolStrategy` | Processar estatísticas das equipes (jogos, vitórias, empates, derrotas, gols pró, gols contra e saldo de gols), aplicar o critério de pontuação via padrão **Strategy (GoF)** e ordenar a classificação. |
| **Estado / Dados em Memória (State)** | Arrays `equipes` e `partidas` | Armazenar em memória durante a sessão os times cadastrados e os placares lançados para consulta imediata dos componentes da aplicação. |

## 3. Fluxo de Comunicação
1. **Cadastro de Equipe (RF-01):** O usuário submete o nome da equipe no formulário -> a camada de apresentação valida duplicidade e atualiza o array `equipes` -> os campos de seleção de partida e a tabela pública são re-renderizados.
2. **Registro de Placar e Recálculo (RF-02 a RF-05):** O usuário seleciona mandante/visitante e informa os gols -> o evento registra o objeto da partida em `partidas` -> `TabelaClassificacaoService.processarTabela()` delega o cálculo de pontos para `PontosCorridosFutebolStrategy` e aplica os critérios de desempate (pontos, saldo de gols e vitórias) -> a interface atualiza a tabela e a lista de jogos finalizados.

## 4. Limitações Arquiteturais Conhecidas
- **Persistência volátil:** Como o estado reside exclusivamente em memória JavaScript (`equipes` e `partidas`), os dados são reiniciados ao recarregar a página do navegador (sem integração com `localStorage` ou banco de dados nesta versão).
- **Controle de acesso simplificado:** Os painéis administrativo e público coexistem na mesma tela sem autenticação de usuário.
