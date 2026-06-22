# Padrão de Requisitos

## Objetivo

Garantir uniformidade e clareza na escrita de Requisitos Funcionais e Não Funcionais.

---

# Requisitos Funcionais (RF)

Devem descrever uma interação direta do ator com o sistema para alcançar um objetivo de negócio.

## Código

Utilizar o prefixo:

RF

Seguido de 3 algarismos sequenciais.

Exemplo:

RF001

---

## Estrutura Obrigatória

Todo requisito funcional deve possuir:

* Descrição clara da ação
* Ator principal
* Pré-condição do sistema
* Fluxo principal detalhado
* Fluxos alternativos e de exceção
* Critérios de aceite em formato BDD

---

# Critérios de Aceite (BDD)

Devem descrever cenários de teste claros e mensuráveis para o requisito.

## Estrutura BDD

Utilizar obrigatoriamente:

Dado (um estado inicial ou contexto)

Quando (uma ação ou evento ocorre)

Então (o resultado esperado do sistema)

---

# Requisitos Não Funcionais (RNF)

Descrevem restrições, qualidades, usabilidade ou limites técnicos que o sistema deve cumprir.

## Código

Utilizar o prefixo:

RNF

Seguido de 3 algarismos sequenciais.

Exemplo:

RNF001

---

## Categorias de RNF

* Segurança (ex: autenticação, controle de acesso, LGPD)
* Desempenho (ex: limites de tempo de carregamento)
* Usabilidade (ex: responsividade de telas)
* Confiabilidade (ex: tratamento de falhas e auditoria)

---

# Organização e Nomenclatura

Os arquivos de requisitos funcionais devem ser salvos na pasta `docs/requisitos/` com o padrão:

[código-do-requisito]-[slug-do-requisito].md

Exemplo:

`docs/requisitos/RF001-cadastro-guias.md`
