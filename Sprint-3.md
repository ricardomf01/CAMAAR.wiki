# Sprint 3 - Qualidade de Código e Cobertura

Esta página consolida as métricas coletadas ao final da Sprint 3 para o projeto CAMAAR.

## 📊 Tabela Resumo de Métricas

| Responsável | Prática / Ferramenta | Métrica Alvo | Status Atual | Resultado |
| :--- | :--- | :--- | :--- | :--- |
| **Hugo** | Refatoração & ABC Score (RubyCritic) | ABC Score < 20 por método | Todos os métodos < 20 | **Aprovado** (Score Geral: 85.43) |
| **Ricardo** | Cobertura de Testes Unitários (SimpleCov) | Cobertura de Linhas > 90% | **91.03%** (741 / 814) | **Aprovado** |
| **Alan** | Testes de Integração (Cucumber & RSpec) | Cobertura de cenários Happy/Sad | 92 cenários / 152 specs | **Aprovado** (100% Passando) |
| **Luan & Leandro** | Documentação de Código (RDoc) | RDoc padronizado e sem erros | 100% dos Controllers documentados | **Aprovado** |

---

## 🛠️ Detalhamento das Entregas

### 1. Refatoração e Complexidade (RubyCritic) - Hugo
- **Meta:** Manter a complexidade (ABC size) de todos os métodos abaixo de 20.
- **Resultado:** Os métodos mais longos dos controllers (`admin_controller`, `passwords_controller`, `formularios_controller` e `resultados_controller`) foram divididos e refatorados. A classe de carregamento de sementes e testes foi movida para um Service Object (`TestDataLoader`).

### 2. Cobertura de Testes Unitários (SimpleCov) - Ricardo
- **Meta:** Aumentar a cobertura de linhas para mais de 90%.
- **Resultado:** Escreveu novos testes para cobrir linhas órfãs nos controllers e models. A cobertura geral de linhas do SimpleCov atingiu **91.03%**.

### 3. Testes de Integração e Cenários Happy/Sad - Alan
- **Meta:** Testar exaustivamente todos os fluxos de sucesso e fluxos alternativos (erros e restrições).
- **Resultado:** Integração completa dos testes do Cucumber (92 cenários) e RSpec (152 specs), garantindo que controles de acesso a administradores, preenchimentos inválidos e datas retroativas sejam devidamente barrados com tratamento adequado.

### 4. Documentação de Código (RDoc) - Luan & Leandro
- **Meta:** Inserir documentação no formato RDoc em cima de todos os métodos criados, respondendo descrição, argumentos, retornos e efeitos colaterais.
- **Resultado:** Todos os controllers da aplicação foram inteiramente documentados. A configuração do RDoc (`.rdoc_options`) foi corrigida para formato YAML para resolver incompatibilidades de geração.
