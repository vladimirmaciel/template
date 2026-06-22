## RN002 - Inativação de Tipos de Exame

*   **Descrição:**
    Um tipo de exame com o switch "ATIVO" desabilitado (status inativo) não deve ser exibido como opção de triagem ou recepção de novos laudos. No entanto, o registro correspondente deve ser mantido no banco de dados para fins de integridade referencial histórica de perícias e laudos já emitidos anteriormente com esse tipo de exame.
*   **Origem:**
    Telas de Cadastro e Edição - Figma (`docs/funcionalidades/tipos-exame/cadastro.png`).
*   **Impacto:**
    Cadastro de Tipos de Exame (RF002), Módulo de Recepção e Triagem.
*   **Status:**
    Inferida
