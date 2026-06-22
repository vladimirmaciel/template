## RN009 - Adição e Remoção Dinâmica de Quesitos

*   **Descrição:**
    No formulário de cadastro e edição de Tipos de Exame, a lista de perguntas periciais deve ser dinâmica:
    1. O botão "+ Novo quesito" adiciona uma nova linha de inputs ("Nº Quesito" e "Pergunta").
    2. O ícone de exclusão (lixeira vermelha) deve ser exibido em todas as linhas apenas quando existirem 2 (dois) ou mais quesitos na lista (permitindo deletar qualquer um deles).
    3. Caso exista apenas 1 (um) quesito na lista, o ícone de lixeira deve ser ocultado para impedir que a lista fique vazia, garantindo a conformidade com a RN003 (Associação Obrigatória).
*   **Origem:**
    Telas do Figma (`docs/funcionalidades/tipos-exame/cadastro.png` e `docs/funcionalidades/tipos-exame/cadastro2.png`).
*   **Impacto:**
    RF002 (Fluxo de Cadastro e Edição de Tipos de Exame).
*   **Status:**
    Inferida (Necessita de validação se o usuário pode remover todos os quesitos ou se a regra de manter pelo menos um ativo está correta).
