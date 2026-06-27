# Wiki - Home

## 👋 Bem vindo à wiki do projeto CAMAAR Engenharia de Software 2026.1 - Turma 2
Esta Wiki tem como finalidade documentar o desenvolvimento do **CAMAAR – Sistema de Avaliação de Atividades Acadêmicas Remotas do CIC**, apresentando as etapas de planejamento, implementação e garantia da qualidade do software ao longo das sprints do projeto.

A documentação busca registrar decisões técnicas, regras de negócio, atribuições da equipe e evidências relacionadas à qualidade do sistema, servindo como instrumento de acompanhamento do desenvolvimento e também como entrega acadêmica do projeto.

## 💼 Visão Geral do Projeto

O **CAMAAR** é uma aplicação web desenvolvida para auxiliar no processo de avaliação acadêmica remota, oferecendo recursos para gerenciamento, aplicação e análise de avaliações de forma centralizada e organizada.

Entre suas principais funcionalidades, destacam-se:

* Criação e manutenção de templates de formulários;
* Geração de formulários de avaliação vinculados às turmas;
* Submissão de respostas pelos participantes;
* Importação e sincronização de informações provenientes do SIGAA;
* Visualização, análise e exportação dos resultados obtidos;
* Controle de permissões com base em perfis de usuário e departamentos.

O desenvolvimento do sistema foi conduzido com base em práticas de Engenharia de Software Ágil, priorizando aspectos como qualidade, modularidade, testabilidade e facilidade de manutenção do código.

## 🌿Política de Branching
O fluxo de versionamento e integração do projeto segue uma estratégia desenhada para garantir a estabilidade do código e facilitar o trabalho em equipe. A nossa política funciona da seguinte maneira:
- **Branches Individuais/Feature** (alan, hugo, leandro, luan, ricardo): Cada membro da equipe possui sua própria branch de trabalho isolada para desenvolver suas tarefas e features.
- **Branches de Sprint (ex: sprint-1):** Funciona como um ambiente de homologação e integração. Ao final de cada sprint, os desenvolvedores abrem um Pull Request (PR) de suas branches individuais para a branch da sprint correspondente.
- **Branch main (default):** Representa o código de produção estável. O código só é enviado (via PR) da branch da sprint para a main após a realização de testes, correção de eventuais bugs e aprovação de que tudo está funcionando conforme o esperado.

## 📊 Planejamento e Métricas
**Atenção Equipe:** É obrigatório atribuir os pontos para todas as histórias de usuário durante o planejamento de cada etapa. Essa pontuação é estritamente necessária para o cálculo da métrica de Velocity do grupo, permitindo medir a quantidade de trabalho entregue por ciclo e ajudando a refinar as estimativas para as próximas sprints.

## 📁Organização da Wiki

### Sprint 1 - Planejamento e Especificação (Primeira parte)
- Levantamento inicial dos requisitos e definição do escopo do projeto CAMAAR;
- Modelagem do banco de dados por meio da criação do MER (Modelo Entidade-Relacionamento) do sistema;
- Configuração inicial do repositório e organização do ambiente de desenvolvimento;
- Realização de um spike de prototipação no Figma para definição preliminar da interface e da experiência do usuário do CAMAAR.

### Sprint 1 - Especificação dos cenários BDD (Segunda parte)
- Criação dos cenários de testes de aceitação das histórias de usuário utilizando Cucumber;
- Abertura de Pull Request (PR) no repositório principal contendo as especificações dos testes.
- Geração do documento com todas as especificações do projeto com o link do repositório e os dados da equipe;
- Criação da wiki.

➡️ [Página da Sprint 1](https://github.com/ricardomf01/CAMAAR/wiki/Sprint-1)

### Sprint 2 - Implementação e Testes
- Implementação das features a partir dos cenários BDD que foram especificados na segunda etapa da Sprint 1;
- Implementação com sucesso dos respectivos testes utilizando o RSpec;
- Documentação das features desenvolvidas na Wiki do repositório;
- Organização e atualização do kanban de issues utilizando a interface de projetos do GitHub (dividido nas lanes: Backlog, Doing e Done - Accepted);
- Atualização do repositório do Github da equipe, incluindo a recomendação de criação de uma branch de versão (release) e a abertura do Pull Request final.

➡️ [Página da Sprint 2](https://github.com/ricardomf01/CAMAAR/wiki/Sprint-2)

### Sprint 3 - Refatoração, Documentação e Cobertura de Testes
- Refatoração dos controllers para reduzir a complexidade e satisfazer ABC Score < 20;
- Aumento da cobertura de testes para acima de 90%;
- Escrita de testes de integração e cenários Happy/Sad;
- Documentação RDoc detalhada de todos os métodos dos controllers.

➡️ [Página da Sprint 3](https://github.com/ricardomf01/CAMAAR/wiki/Sprint-3)

## Sprints
* [[Sprint 1]]
* [[Sprint 2]]
* [[Sprint 3]]

## Grupo
| Nome | Matrícula|
|----------|----------|
| Alan dos Santos Dias| 232007830| 
| Hugo Macedo Ramos   | 221037634| 
| Leandro Souza da Silva| 211031109| 
| Luan Ribeiro dos Santos  | 232036958   | 
| Ricardo Martins Fortes | 190044179 | 
