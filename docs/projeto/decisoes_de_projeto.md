# Decisões de Projeto — Gestão de Torneios Esportivos Amadores

## 1. Aplicação Web Autocontida em HTML, CSS e JavaScript Puro
- **Decisão:** Implementar a aplicação web em um arquivo autocontido (`src/index.html`) utilizando HTML5, CSS3 e JavaScript puro no navegador, sem dependência de servidor backend ou frameworks pesados nesta versão.
- **Justificativa:** Facilita a execução imediata em qualquer navegador para demonstração e testes, reduz a complexidade de configuração de ambiente e atende aos requisitos funcionais centrais (RF-01 a RF-05).
- **Trade-offs:** Menor separação física entre arquivos na versão atual e ausência de persistência em banco de dados externo.

## 2. Organização em Camadas Lógicas e Separação de Responsabilidades (MVC / Camadas)
- **Decisão:** Separar a interface (formulários, tabela de classificação e lista de jogos), a lógica de domínio/serviço (`TabelaClassificacaoService`) e os dados em memória (`equipes` e `partidas`).
- **Justificativa:** Evita acoplamento excessivo e código monolítico, facilitando a manutenção e os testes da regra de classificação.
- **Trade-offs:** Exige disciplina na organização do código dentro do script para manter a separação clara.

## 3. Padrão Comportamental Strategy para Cálculo de Pontuação
- **Decisão:** Encapsular o cálculo de pontuação em estratégias (ex.: `PontosCorridosFutebolStrategy`) delegadas por `TabelaClassificacaoService`.
- **Justificativa:** Permite alterar ou adicionar critérios de pontuação/modalidades sem reescrever estruturas condicionais rígidas no serviço de classificação.
- **Trade-offs:** Adiciona uma pequena camada de abstração para um domínio inicialmente focado em pontos corridos no futebol.

## 4. Armazenamento em Memória na Versão Atual
- **Decisão:** Manter os arrays `equipes` e `partidas` em memória durante a execução da página, sem persistência em servidor ou `localStorage` nesta entrega.
- **Justificativa:** Atende ao escopo imediato da demonstração e validação dos fluxos de cadastro e recálculo de tabela.
- **Trade-offs:** Os dados são apagados ao recarregar a página (registrado como limitação conhecida para evoluções futuras).
