# Projeto Compra Coletiva por Proximidade

Uma plataforma web para conectar vizinhos e permitir que eles aproveitem descontos de compras online em grupo, otimizando o frete e fortalecendo a comunidade local.

## Índice

- [Projeto Compra Coletiva por Proximidade](#projeto-compra-coletiva-por-proximidade)
  - [Índice](#índice)
  - [Sobre o Projeto](#sobre-o-projeto)
  - [Principais Funcionalidades](#principais-funcionalidades)
  - [Como Funciona (Fluxo do Usuário)](#como-funciona-fluxo-do-usuário)
  - [Estrutura de Dados (Requisitos Funcionais)](#estrutura-de-dados-requisitos-funcionais)
    - [1. Usuários](#1-usuários)
    - [2. Grupos de Compra](#2-grupos-de-compra)
    - [3. Participação nos Grupos](#3-participação-nos-grupos)
    - [4. Transações Financeiras](#4-transações-financeiras)

## Sobre o Projeto

Este projeto é uma plataforma que conecta pessoas geograficamente próximas para que possam, juntas, aproveitar descontos de compras em grande quantidade na internet. Um usuário encontra uma oferta, cria um grupo, e a plataforma ajuda a encontrar outros interessados na vizinhança para completar a quantidade necessária para o desconto, além de facilitar a logística de pagamento e retirada dos produtos.

## Principais Funcionalidades

* **Criação de Grupos de Compra:** Usuários podem criar ofertas detalhando o produto, o desconto e a quantidade necessária.
* **Busca por Proximidade:** O recurso principal permite que os usuários encontrem grupos de compra abertos em sua vizinhança.
* **Pagamento Seguro e Intermediado:** A plataforma retém o pagamento dos participantes e só repassa o valor ao criador do grupo após a confirmação de recebimento dos itens.
* **Gerenciamento de Participação:** Usuários podem entrar e sair de grupos, e o sistema gerencia o preenchimento das vagas.
* **Acompanhamento de Status:** Tanto o criador quanto os participantes podem acompanhar o ciclo de vida do grupo, desde "Aberto" até "Finalizado".

## Como Funciona (Fluxo do Usuário)

1.  Um **usuário** (criador) cadastra um novo **grupo de compra** com todos os detalhes do produto e da oferta.
2.  Outros **usuários** visualizam os grupos abertos que estão geograficamente próximos a eles.
3.  Ao se interessar, um usuário se junta ao grupo, gerando um registro de **participação**.
4.  O sistema direciona o participante para o pagamento, gerando uma **transação financeira** cujo valor fica retido na plataforma.
5.  Quando o número necessário de participantes é atingido, o status do grupo muda para "Completo", e o criador é notificado para efetuar a compra do produto no site original.
6.  Após o criador receber os produtos e distribuí-los, os participantes confirmam no sistema que receberam seus itens.
7.  Apenas quando todos os participantes confirmarem o recebimento, a plataforma inicia uma nova transação para repassar o dinheiro acumulado ao criador do grupo.

## Estrutura de Dados (Requisitos Funcionais)

Esta seção descreve as informações que o sistema precisa gerenciar para funcionar corretamente.

### 1. Usuários

-   O sistema precisa ter um cadastro completo de seus **usuários**.
-   Para cada usuário, precisamos armazenar informações básicas de identificação e contato, como `nome completo`, `e-mail` e `telefone`. O e-mail será usado para login.
-   Por segurança e para viabilizar transações financeiras, é necessário guardar o `CPF` de cada usuário.
-   A funcionalidade principal depende da localização. Portanto, o sistema deve registrar a `localização precisa de cada usuário` (coordenadas geográficas são ideais) para permitir a busca por ofertas próximas.
-   O sistema também deve registrar a data de cadastro de cada usuário.

### 2. Grupos de Compra

-   Esta é a entidade central do sistema. Um "grupo de compra" representa uma oferta criada por um usuário.
-   Cada grupo de compra é iniciado por um **usuário** específico do sistema, e precisamos saber quem ele é.
-   Um grupo precisa ter informações descritivas claras, como um `título`, uma `descrição detalhada` da oferta, o `link para a página do produto` e uma `URL de imagem` do item.
-   Para a mecânica do desconto funcionar, o sistema deve armazenar:
    -   O `preço original` de uma unidade do produto.
    -   A `quantidade total de itens` necessária para ativar o desconto.
    -   O `percentual de desconto` oferecido.
-   Cada grupo deve ter um `local de retirada` definido pelo criador, com uma descrição textual e também as `coordenadas geográficas precisas`.
-   Os grupos possuem um ciclo de vida. Eles precisam ter um `status` que indique sua fase atual (ex: Aberto para membros, Completo, Compra Realizada, Finalizado, Cancelado).
-   Deve haver um registro de quando o grupo foi criado e uma `data limite` para que outras pessoas possam se juntar.

### 3. Participação nos Grupos

-   O sistema deve ser capaz de registrar a relação entre **usuários** e **grupos de compra**.
-   Precisamos saber exatamente quais usuários se inscreveram em quais grupos.
-   Para cada participação, é necessário registrar a `data em que o usuário se juntou` ao grupo.
-   A participação de um usuário em um grupo também terá seu próprio `status` individual (ex: Aguardando Pagamento, Pagamento Confirmado, Item Recebido).

### 4. Transações Financeiras

-   A segurança financeira é um pilar do sistema. Os pagamentos dos participantes devem ser intermediados pela plataforma.
-   O sistema deve registrar todas as **transações financeiras**.
-   Cada transação de pagamento de um participante deve estar associada à sua participação específica em um grupo.
-   Uma transação precisa conter o `valor`, a `data` em que foi realizada e seu `status` (ex: Pendente, Aprovada, Rejeitada).
-   O sistema deve diferenciar os tipos de transação: o `pagamento feito por um participante` para a plataforma e o `repasse do valor total` da plataforma para o criador do grupo.


<!-- ## Tecnologias Utilizadas (Exemplo)

Esta seção deve ser preenchida com as tecnologias que serão usadas no projeto.

* **Backend:** Node.js com Express.js
* **Frontend:** React com Vite
* **Banco de Dados:** PostgreSQL com PostGIS para geolocalização
* **Autenticação:** JWT (JSON Web Tokens)
* **Gateway de Pagamento:** API do Mercado Pago / Stripe

## Como Começar (Guia de Instalação)

Esta seção deve conter as instruções para configurar o ambiente de desenvolvimento e rodar o projeto localmente.

### Pré-requisitos

* Node.js (versão 18 ou superior)
* NPM ou Yarn
* Docker (para o banco de dados)

### Instalação

1.  Clone o repositório:
    ```sh
    git clone [https://github.com/seu-usuario/seu-repositorio.git](https://github.com/seu-usuario/seu-repositorio.git)
    ```
2.  Navegue até a pasta do backend e instale as dependências:
    ```sh
    cd backend
    npm install
    ```
3.  Navegue até a pasta do frontend e instale as dependências:
    ```sh
    cd ../frontend
    npm install
    ```
4.  Suba o container do banco de dados com Docker Compose:
     ```sh
    cd ..
    docker-compose up -d
    ```
5.  Configure as variáveis de ambiente criando um arquivo `.env` em cada pasta (backend/frontend).

### Rodando a Aplicação

1.  Inicie o servidor do backend:
    ```sh
    cd backend
    npm run dev
    ```
2.  Inicie o servidor do frontend em outro terminal:
    ```sh
    cd frontend
    npm run dev
    ``` -->