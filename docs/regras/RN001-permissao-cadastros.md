## RN001 - Restrição de Acesso ao Painel de Cadastros

*   **Descrição:**
    Apenas usuários autenticados com o perfil de Administrador do Sistema possuem permissão para visualizar, acessar e interagir com o Painel de Cadastros e seus respectivos submódulos. Para os demais perfis (Médicos Legistas, Auxiliares e Atendentes), o atalho de Configurações (ícone de engrenagem) deve ficar invisível e qualquer tentativa de acesso direto via URL deve ser bloqueada com retorno de erro de autorização.
*   **Origem:**
    Tela de Configurações - Figma (`docs/funcionalidades/cofiguracaoes.png`).
*   **Impacto:**
    Painel de Cadastros (RF001) e segurança de rotas do sistema.
*   **Status:**
    Confirmada
