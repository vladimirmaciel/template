# RF001 - Painel de Cadastros e Configurações

*   **Descrição:** O sistema deve apresentar uma tela centralizadora contendo atalhos para os submódulos de parametrização e cadastros gerais do sistema IML.
*   **Ator:** Administrador do Sistema
*   **Pré-condição:** O usuário deve estar autenticado com perfil administrativo.

## Fluxo Principal
1. O usuário clica no ícone de configurações (engrenagem) no cabeçalho ou no ícone correspondente na barra lateral esquerda.
2. O sistema exibe o painel de Cadastros com os seguintes cartões de atalho:
    *   Tipos de Exame
    *   Respostas dos Quesitos
    *   Exames Periciais
    *   Modelos de Preenchimento
    *   Autoridade Requisitante
    *   Órgãos
3. O usuário seleciona e clica em um dos cartões.
4. O sistema redireciona o usuário para a tela correspondente do submódulo selecionado.

## Fluxos Alternativos e de Exceção
*   **FA01 - Acesso Negado para Usuário Comum:**
    1. Um usuário autenticado sem permissões administrativas tenta acessar o painel de cadastros.
    2. O sistema bloqueia a visualização da tela, redireciona o usuário para a página inicial e exibe um alerta de acesso negado.

## Critérios de Aceite (BDD)
*   **Cenário 1: Exibição bem-sucedida do painel**
    *   **Dado** que o Administrador está autenticado na Página Inicial
    *   **Quando** clica no atalho de Configurações
    *   **Então** o sistema exibe a página "Cadastros" contendo os 6 cartões de atalhos correspondentes.

*   **Cenário 2: Redirecionamento de atalho**
    *   **Dado** que o Administrador está visualizando o painel de Cadastros
    *   **Quando** clica no cartão "Tipos de Exame"
    *   **Então** o sistema redireciona o usuário para a listagem de Tipos de Exame.
