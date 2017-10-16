## Histórico de Revisões
| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|13/10/2017|1.0|Criação do documento|Eduardo Brasil|
|15/10/2017|1.0|preenchimento dos itens 3 e 4|Eduardo Brasil|
***
## Sumário

1. [Rastreabilidade](#1-rastreabilidade)

2. [Épicos](#2-Épicos)

3. [Features](#3-features)

4. [Matriz de rastreabilidade](#4-matriz-de-rastreabilidade)


# 1. Rastreabilidade

Os requisitos deste projeto foram divididos entre épicos e features e posteriormente serão subdivididos em historias que serão escritas neste documento ao longo do projeto.

**EP =** Épico.

**F =** Feature.

## 2. Épicos

Abaixo segue uma lista com os épicos encontrados inicialmente no projeto

* EP01 - Gerenciar usuário
* EP02 - Administrar produto
* EP03 - Selecionar empresa
* EP04 - Administrar Carrinho
* EP05 - Gerar Relatorio

|id|Ação|Descrição|Escopo|Critério de sucesso|
|:----:|:------:|:---------:|:---------:|:---------:|
|EP01|Gerenciar usuário|Para utilizador do sistema que deseja se cadastrar, visualizar editar e excluir suas informações |Criar,remover,atualizar e visualização dos dados na tela| Cadastro de todos os usuários com sucesso.|
|EP02|Administrar produto|Para utilizador do sistema que deseja cadastrar, visualizar editar e excluir novos produtos com os atributos necessários |Criar,remover,atualizar e visualizar dos dados na tela | Cadastro de todos os produtos com sucesso.|
|EP03|Administrar Empresa|Para utilizador do sistema visualize as empresas afim de que se possa interagir com os seus catálogos | visualizar dos dados na tela contendo o nome das empresas | Empresa seja selecionada com sucesso.|
|EP04|Administrar Carrinho|Para utilizador do sistema que deseja cadastrar, visualizar editar e excluir produtos de que foram adquiridos pelo cliente |carrinho de compras apresentando e visualizando os dados na tela contendo os itens associados a um cliente |Carrinho de compras atualizado com sucesso.|
|EP05|Gerar relatório|Para utilizador do sistema que deseja gerar um relatório com as informações dos clientes | exportar relatórios em formatos distintos|Relatório gerado e exportado com sucesso|


## 3. Features

#### EP01 Gerenciar usuário
* F01 - Manter usuário
* F02 - Manter administrador
* F03 - Autenticação do usuário

| Épico Associado | Id | Feature | Utilização |
|:----:|:------:|:---------:|:-----:|
|EP01 Gerenciar usuário|F01|Manter Usuário|Criação, edição, exclusão e visualização de dados do usuario.|
|EP01 Gerenciar usuário|F02|Manter Administrador|Criação, edição, exclusão e visualização de dados de usuario do sistema.|
|EP01 Gerenciar usuário|F03|Autenticação do usuário|login, logoff.|

#### EP02 - Administrar produto
* EP02 F01 - Manter produto
* EP02 F02  - Manter catalogo

| Épico Associado | Id | Feature | Utilização |
|:----:|:------:|:---------:|:-----:|
|EP02 Administrar produto|F01|Manter produto|Criação, edição, exclusão, visualização e pesquisa de produtos|
|EP02 Administrar produto|F02|Manter catalogo|Criação, edição, exclusão e visualização de dados do catalogo.|


#### EP03 - Selecionar empresa
* EP03 F01 - Manter empresa
* EP03 F02 - Manter catalogo

| Épico Associado | Id | Feature | Utilização |
|:----:|:------:|:---------:|:-----:|
|EP03 - Selecionar empresa|F01|Manter empresa|Criação, edição, exclusão, visualização e pesquisa de dados do usuario.|
|EP03 - Selecionar empresa|F02|Manter catalogo|visualização e seleção de dados da empresa.|

#### EP04 - Administrar Carrinho

* EP04 F02 - Carrinho de compras
* EP04 F03 - Manter registros de produtos

| Épico Associado | Id | Feature | Utilização |
|:----:|:------:|:---------:|:-----:|
|EP04 - Administrar Carrinho|F01|Carrinho de compras| adição, exclusão e visualização de produtos no carrinho de compras do cliente.|
|EP04 - Administrar Carrinho|F02|Manter registros de produtos|mantem informações sobre as vendas dos produtos assim como visualiza diversos relatórios|

#### EP05 - Gerar relatório

*  F01 - Gerar relatório usuário 

| Épico Associado | Id | Feature | Utilização |
|:----:|:------:|:---------:|:-----:|
|EP05 - Gerar relatório|F01|Gerar relatório de usuário| Relatório apresentando apresentado em formato PDF e ODT e Doc.|


## 4. Matriz de rastreabilidade 

Segundo o Guia PMBOK®, a matriz de rastreabilidade dos requisitos associa os requisitos às suas origens e os rastreia durante todo o ciclo de vida do projeto.

_Nesta tabela não consta as histórias de usuário pois as mesmas serão escritas ao longo do desenvolvimento e posteriormente inseridas na matriz de rastreabilidade_
 
![Tabela de rastreabilidade](https://i.imgur.com/amLYuiX.png)