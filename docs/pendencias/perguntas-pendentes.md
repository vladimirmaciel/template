# Controle de Perguntas Pendentes (Reviewer)

*   **Responsável pela Revisão:** Requirements Reviewer
*   **Data de Emissão:** 21/06/2026
*   **Objetivo:** Consolidar dúvidas críticas que precisam de validação expressa com a equipe de negócios (gestor Genilson) a respeito do painel de cadastros e do gerenciamento de tipos de exames.

---

## 1. Dúvidas Críticas a Validar (Genilson)

### Pergunta 1: Permissões de Acesso ao Painel de Cadastros
*   **Contexto:** O protótipo exibe atalhos para configurações críticas do sistema (Tipos de Exame, Respostas dos Quesitos, etc.).
*   **Dúvida:** Além do Administrador do Sistema, perfis como o Médico Legista ou Diretores Regionais terão permissão de leitura ou edição em cadastros específicos (como "Modelos de Preenchimento" ou "Respostas dos Quesitos"), ou o acesso é 100% restrito ao Administrador?
*   **Impacto:** RF001, RN001.
*   **Status:** Pendente.

---

### Pergunta 2: Diferenciação entre "Tipos de Exame" e "Exames Periciais"
*   **Contexto:** A tela apresenta dois cards de cadastros distintos com nomenclaturas semelhantes.
*   **Dúvida:** Qual é a diferença conceitual e operacional entre as opções de cadastro de "Tipos de Exame" e "Exames Periciais"?
*   **Impacto:** RF001.
*   **Status:** Pendente.

---

### Pergunta 3: Edição de Quesitos em Laudos Históricos
*   **Contexto:** Se um Tipo de Exame é editado (ex: o texto de um quesito/pergunta é alterado ou um quesito é removido).
*   **Dúvida:** Como deve ser o comportamento do sistema para laudos que já foram preenchidos e assinados no passado usando a versão anterior desses quesitos? Os laudos antigos devem manter o texto histórico das perguntas ou o sistema deve atualizar dinamicamente? (Nossa inferência é que o histórico deva ser mantido inalterado).
*   **Impacto:** RF002, RN002.
*   **Status:** Pendente.

---

### Pergunta 4: Exclusividade de Realização de Exames Odontológicos
*   **Contexto:** O toggle switch "Tipo de Exame para Odonto Legista ?" permite classificar o exame.
*   **Dúvida:** Um exame marcado como "para Odonto Legista" pode ser realizado por um Médico Legista comum, ou a sua realização é 100% restrita ao perfil de Odonto Legista?
*   **Impacto:** RN004.
*   **Status:** Pendente.

---

### Pergunta 5: Dinâmica do Botão "+ Novo quesito" e Exclusão (Lixeira)
*   **Contexto:** O protótipo do Figma exibe o botão "+ Novo quesito" e ícones de lixeira vermelha ao lado de cada pergunta (cadastro2.png), porém a ação não é descrita nos documentos de negócio fornecidos (Notion).
*   **Dúvida:** A regra de negócio inferida está correta? (A saber: permitir adição ilimitada de quesitos periciais, exibindo a lixeira de exclusão apenas quando houver 2 ou mais perguntas, e ocultando a lixeira caso reste apenas 1 quesito para evitar que um Tipo de Exame seja criado sem perguntas associadas?)
*   **Impacto:** RF002, RN009.
*   **Status:** Pendente.

---

## 2. Histórico de Decisões
*(Tabela de controle a ser preenchida após as respostas da equipe de negócios)*

| ID | Pergunta / Dúvida | Resposta / Decisão | Data | Versão Documentada |
| :--- | :--- | :--- | :--- | :--- |
| - | - | - | - | - |
