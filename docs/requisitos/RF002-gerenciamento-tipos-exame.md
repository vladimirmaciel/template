# RF002 - Gerenciamento de Tipos de Exame

*   **Descrição:** O sistema deve permitir ao usuário gerenciar (listar, pesquisar, cadastrar, editar e visualizar quesitos) os Tipos de Exame cadastrados no sistema.
*   **Ator:** Administrador do Sistema
*   **Pré-condição:** O usuário deve estar acessando o sistema com perfil de Administrador e selecionar a opção no painel de cadastros (RF001).

## Fluxo Principal (Listagem e Consulta de Quesitos)
1. O usuário clica no cartão "Tipos de Exame" no painel de cadastros (RF001).
2. O sistema exibe a listagem dos Tipos de Exame contendo: Número sequencial, Nome do Tipo de Exame e as ações "Quesitos" e "Editar".
3. O usuário digita uma palavra-chave no campo de pesquisa e clica em "Buscar".
4. O sistema filtra a tabela exibindo apenas os resultados correspondentes.
5. O usuário clica na ação "Quesitos" de um registro.
6. O sistema abre uma gaveta (painel direito) exibindo as perguntas periciais vinculadas ordenadamente (ex: "1º Se houve morte").
7. O usuário clica no ícone "X" no topo da gaveta.
8. O sistema fecha a gaveta.

## Fluxos Alternativos e de Exceção
*   **FA01 - Cadastrar Novo Tipo de Exame:**
    1. Na tela de listagem, o usuário clica em "+ Adicionar Tipo de Exame".
    2. O sistema exibe o formulário de criação com o switch "ATIVO" ativado por padrão.
    3. O usuário insere o Nome (obrigatório), a Descrição (opcional), configura se é um exame para Odonto Legista (Sim/Não) e insere as perguntas (Nº Quesito e Pergunta).
    4. O usuário clica no botão "Cadastrar".
    5. O sistema valida os campos obrigatórios, salva o registro, retorna à listagem e exibe o toast: "Tipo de exame cadastrado com sucesso!".

*   **FA02 - Editar Tipo de Exame:**
    1. Na tela de listagem, o usuário clica na ação "Editar" de um registro.
    2. O sistema abre o formulário preenchido com as informações atuais do tipo de exame.
    3. O usuário altera os dados e clica em "Salvar".
    4. O sistema atualiza o registro, retorna à listagem e exibe o toast: "Tipo de exame atualizado com sucesso!".

*   **FA03 - Adicionar e Remover Quesitos Dinamicamente:**
    1. No formulário de cadastro ou edição, o usuário visualiza apenas uma linha de quesito (sem ícone de lixeira).
    2. O usuário clica em "+ Novo quesito".
    3. O sistema adiciona uma nova linha de inputs vazia e exibe o ícone da lixeira (trash can) em todas as linhas (conforme RN009).
    4. O usuário clica no ícone de lixeira de uma linha indesejada.
    5. O sistema remove instantaneamente a linha correspondente.
    6. Se restar apenas uma linha, o sistema oculta novamente os ícones de lixeira para evitar remoção total (RN003).

## Critérios de Aceite (BDD)
*   **Cenário 1: Visualização de quesitos na gaveta lateral**
    *   **Dado** que o Administrador está visualizando a listagem de Tipos de Exame
    *   **Quando** clica na ação "Quesitos" do registro "Cadavérico"
    *   **Então** o sistema abre a gaveta lateral direita contendo as perguntas associadas configuradas.

*   **Cenário 2: Validação de obrigatoriedade no cadastro**
    *   **Dado** que o Administrador está no formulário de cadastro de Tipo de Exame
    *   **Quando** deixa o campo "Nome" vazio e clica em "Cadastrar"
    *   **Então** o sistema impede o salvamento e destaca o campo "Nome" com alerta de erro.

*   **Cenário 3: Exclusão de linha de quesito**
    *   **Dado** que o formulário possui mais de um quesito adicionado
    *   **Quando** o usuário clica no ícone de lixeira de um quesito
    *   **Então** o sistema remove imediatamente a linha de inputs da tela.
