# gqs-lista-03-analis-req
# IntegraMed - Plataforma de Telemedicina

Este repositório contém a documentação técnica e o *pitch* estrutural de uma plataforma de telemedicina (**IntegraMed**), desenvolvidos para a disciplina de **Garantia da Qualidade de Software (GQS)** do curso de Ciência da Computação do **Centro Universitário Una - Barreiro**.

## Equipe Desenvolvedora
* Cauã Parreiras Vieira RA: 32516918
* Maria Luísa do Carmo Cardoso RA: 325116932
* Yasmim Aparecida Souza de Paula RA: 32612974

---

## Finalidade dos Arquivos de Requisitos

Abaixo está o detalhamento e o propósito de cada arquivo criado e disponibilizado neste repositório:

### 1. Documentação Técnica (`Trabalho_3_UNA_Plataforma_Telemedicina.pdf`)
Este arquivo é o documento formal do projeto e tem como objetivo consolidar toda a especificação técnica e o planejamento da plataforma. Ele serve como o guia principal de desenvolvimento e testes, contendo:

* **Escopo e Requisitos:** Definição clara do que está dentro (*In-Scope*) e fora (*Out-of-Scope*) do projeto, além da listagem de Requisitos Funcionais (ex: Agendamento, Prontuário, Prescrição) e Não Funcionais (Segurança, LGPD, Alta Disponibilidade).
* **Modelagem de Dados e Arquitetura:** Apresentação do Diagrama Entidade-Relacionamento (DER) e do Diagrama de Classes, que mapeiam o banco de dados e as regras de negócio.
* **Gestão de Código:** Estruturação da estratégia de controle de versão utilizando GitFlow e do pipeline de Integração e Entrega Contínua (CI/CD).
* **Plano de Garantia da Qualidade (QA):** Definição de cenários críticos de teste passo a passo (Agendamento, Inicialização de Sala e Emissão de Prescrição) para garantir a estabilidade do sistema.

### 2. Pitch Técnico (PowerPoint)
A apresentação visual tem o propósito de comunicar de forma ágil e executiva os pilares do sistema IntegraMed. Ela é utilizada para:

* **Ilustrar visualmente** o problema resolvido e as funcionalidades essenciais da plataforma.
* **Resumir os diagramas** de classes e de dados para facilitar o entendimento arquitetural por parte das partes interessadas (*stakeholders*).
* **Apresentar o fluxo de trabalho** da equipe de forma didática, reforçando as políticas de *Code Review* e automação (CI/CD) antes da execução dos cenários de teste.
