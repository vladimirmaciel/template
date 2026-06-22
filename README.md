# Template de Documentação de Requisitos e Regras de Negócio

Este repositório serve como um **boilerplate/template profissional** para a fase de levantamento de requisitos, análise de protótipos (Figma/UX) e documentação de regras de negócio. Ele foi estruturado para ser utilizado tanto por analistas de requisitos humanos quanto por agentes de Inteligência Artificial de forma padronizada.

---

## 📂 Estrutura do Projeto

* 📁 **`.ai/`**: Contém o contexto do projeto direcionado para agentes de IA (`PROJECT_CONTEXT.md`), garantindo o alinhamento da persona.
* 📁 **`agents/`**: Instruções e papéis específicos para os agentes autônomos de IA (ex: Business Analyst, Requirements Analyst, Reviewer).
* 📁 **`rules/`**: Guias e padrões obrigatórios para escrita e análise funcional:
  * [analysis-rules.md](rules/analysis-rules.md): Diretrizes para pensamento crítico e detecção de lacunas.
  * [documentation.md](rules/documentation.md): Regras de idioma, clareza e rastreabilidade.
  * [requirements-standard.md](rules/requirements-standard.md): Padrão de escrita de Requisitos Funcionais (RF) e Não Funcionais (RNF) com critérios de aceite em BDD.
* 📁 **`skills/`**: Habilidades em Markdown para guiar o fluxo de trabalho passo a passo (ex: Análise de Figma, Example Mapping, Geração de Requisitos).
* 📁 **`docs/`**: Onde a documentação específica do projeto real deve residir:
  * `funcionalidades/`: Protótipos, fluxos e telas de interface.
  * `regras/`: Regras de Negócio (RN) identificadas.
  * `requisitos/`: Requisitos Funcionais (RF) e Não Funcionais (RNF) no formato padrão.
  * `pendencias/`: Dúvidas, perguntas pendentes e notas de reuniões de alinhamento.

---

## 🚀 Como Utilizar para um Novo Projeto

Ao iniciar um novo projeto utilizando este template, siga os passos abaixo:

1. **Obter a estrutura base**:
   Se você já clonou ou tem acesso a este repositório, crie um novo projeto puxando a branch `template`:
   ```bash
   git checkout template
   ```
2. **Crie uma branch para o projeto**:
   ```bash
   git checkout -b nome-do-seu-projeto
   ```
3. **Alimente a pasta `docs/`**:
   * Adicione as imagens dos fluxos ou protótipos Figma em `docs/funcionalidades/`.
   * Mapeie as regras em `docs/regras/` seguindo o formato `RNxxx-[nome].md`.
   * Crie as especificações formais em `docs/requisitos/` seguindo o formato `RFxxx-[nome].md`.
   * Liste as perguntas e pendências a serem validadas com o cliente em `docs/pendencias/`.

---

## 🛠️ Padrões Principais

### Requisitos Funcionais (RF)
Devem ser salvos em `docs/requisitos/RFxxx-[slug].md` e obrigatoriamente possuir:
1. **Descrição clara** do objetivo de negócio.
2. **Ator principal**.
3. **Pré-condições**.
4. **Fluxo Principal** (passo a passo do caminho feliz).
5. **Fluxos Alternativos e Exceções**.
6. **Critérios de Aceite em formato BDD** (Dado / Quando / Então).

### Regras de Negócio (RN)
Devem ser salvas em `docs/regras/RNxxx-[slug].md` com o formato:
* **Código e Nome**
* **Descrição**
* **Origem (Rastreabilidade)**
* **Status** (Confirmada, Pendente ou Inferida)
