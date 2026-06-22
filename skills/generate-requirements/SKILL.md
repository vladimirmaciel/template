# Skill: Geração de Requisitos

# Objetivo

Transformar insumos de negócio, comportamentos identificados e análises de protótipos em especificações formais de Requisitos Funcionais (RF) com Critérios de Aceite (BDD).

---

# Entrada

* análise de tela ou fluxo realizada (Figma)
* regras de negócio mapeadas (RN)
* documentos de negócio ou notas de reunião
* respostas de dúvidas anteriores

---

# Processo

## 1. Identificar Requisito

Definir:

* código sequencial único (RFxxx)
* nome claro da funcionalidade
* ator (quem realiza a ação)
* pré-condição (estado do sistema exigido antes do fluxo)

---

## 2. Escrever Fluxos

Descrever passo a passo as interações do ator e respostas do sistema:

### Fluxo Principal

Passo a passo do caminho feliz para sucesso da ação.

### Fluxos Alternativos e Exceção

Desvios do fluxo principal ou tratamento de erros.

---

## 3. Escrever Critérios de Aceite

Adotar o formato BDD para cenários principais:

Dado (estado do sistema)

Quando (ação executada)

Então (resultado final)

---

## 4. Validar contra Regras

Garantir:

* ausência de código ou definições de arquitetura
* conformidade com as Regras de Documentação
* vinculação clara a regras de negócio (RNs)

---

# Saída Esperada

Formato:

RFxxx - Nome da funcionalidade

Descrição:

O sistema deve...

Ator:

Quem executa?

Pré-condição:

O que precisa existir?

Fluxo principal:

1.
2.
3.

Fluxos alternativos:

...

Critérios de aceite:

Dado

Quando

Então
