# **Visão**

##  ***#Revendedora***

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
04/09/2017|1.0|preenchimento dos itens 1..6|Eduardo Brasil
14/10/2017|1.0|preenchimento do item 6|Eduardo Brasil
15/10/2017|1.0|Sumário|Eduardo Brasil

## Sumário

1. [Introdução](#1-Introdução)

2. [Posicionamento](#2-posicionamento)

3. [Descrições dos Envolvidos e Usuários](#3-Descrições-dos-Envolvidos-e-Usuários)

4. [Ambiente do usuário](#4-ambiente-do-usuário)

5. [Visão Geral do Sistema](#5-Visão-Geral-do-Sistema)

6. [Requisitos Funcionais do Sistema](#6-Requisitos-Funcionais-do-Sistema)

7. [Requisitos não funcionais do sistema](#7-Requisitos-não-Funcionais-do-Sistema)
#### 1. Introdução
Este documento tem como intenção, analisar e definir os recursos necessários para realizar com sucesso o desenvolvimento do software **#Revendedora**. Para isso, será necessária a elaboração de alguns artefatos, historias de usuário, diagrama de classe planejamentos das sprints que serão apresentados ao longo deste documento e  que são necessários para satisfazer de forma completa os usuários na utilização deste software.

##### 1.1 Finalidade
Este documento contém os fatores mais relevantes que levarão à construção da do software **#Revendedora**. Esse projeto será desenvolvido pelos estudantes da Universidade de Brasília, campus Gama/DF (FGA). Serão apresentadas aqui todas as principais características, finalidades e motivações para o desenvolvimento dessa aplicação, também irá descrever características gerais do sistema, os envolvidos no seu desenvolvimento assim como o publico alvo.

##### 1.2 Escopo
O **#Revendedora** permite que as revendedoras de produtos cosméticos a gerenciar o seu negócio de modo que passe a ter um maior controle sobre o seu negócio.
Várias empresas de cosméticos vendem seus produtos não somente através de e commerce e pontos de lojas comerciais mas também através de revendedoras que gerenciam seu próprio negócio através da revenda destes produtos cosméticos.
Este software irá auxiliar no gerenciamento desse pequeno negócio, onde será possível escolher com qual empresa que a revendedora trabalha, assim como o cadastro de clientes e produtos, além de gerenciar a parte financeira da revendedora 
##### 1.3 Visão Geral
Utilizaremos este documento como uma maneira de organizar as informações necessárias para futuras atividades do projeto em desenvolvimento. Informações a cerca do contexto do projeto, funcionalidades, e características serão organizados neste documento de forma que facilite processo de desenvolvimento do projeto.

#### 2. Posicionamento

##### 2.1 Descrição do Problema
Surgido por uma necessidade de manter um controle a respeito de finanças, estoque e cliente, e evitar  

O problema de|falta de controle no gerenciamento do negócio
-------------|-------------------------------------
Afeta|Revendedoras.
Cujo impacto é|erros na parte contábil e produtos não catalogados no estoque|
Uma solução seria|Uma plataforma que auxilie no gerenciamento tanto da parte contábil como no estoque existente.

##### 2.2 Sentença de Posição do Sistema

Para|Revendedoras
-----|------------------------------
Que|Necessitam acompanhar e monitorar suas vendas.
O| **#Revendedora** auxilia as pessoas que trabalham com cosméticos
Que|Desejam maior controle sobre seu negócio
O **#Revendedora**|É um _software_ que possibilita o usuário gerenciar seu negócio 
Que|Auxilia em uma gestão mais eficaz 
Diferente de|Do método atual onde todas as informações são armazenadas de forma manual.
Nosso sistema|Será uma auxilio para controlar a gestão deste negócio.

#### 3. Descrições dos Envolvidos e Usuários

##### 3.1 Resumo dos Envolvidos

Nome|Descrição|Responsabilidades|Interesse|Decisão
----|---------|-----------------|---------|-------------------------------
**Revendedora**|Pessoa que cadastra clientes e produtos|Cadastrar clientes e produtos na plataforma |Alto|Médio
**Desenvolvedores e Gerentes**|Profissionais da área que implementarão e integrarão o projeto descrito| desenvolver o sistema e escrever documentos posteriores|Alto|Alto

##### 3.2 Resumo dos Usuários

Nome|Descrição
----|--------------------------------------------------------------------------------
Revendedora|Cadastra funcionários e gerencia o estoque
Administradores do Sistema|Responsáveis por manter as informações no sistema

##### 3.3 Principais Necessidades dos Usuários ou dos Envolvidos

Necessidade|Prioridade|Preocupações|Solução Atual|Solução Proposta
-----------|----------|------------|-------------|-----------------------------------------------


* **Alta:** Alta necessidade no sistema deve ser implementado primeiramente.
* **Média:** Necessário ao sistema, porém pode ser implementado posteriormente. 
* **Baixa:** A falta da  implementação não gera gera percas ao sistema, podendo ser implementado por ultimo.

#### 4. Ambiente do Usuário
O sistema será implementado e testado em um servidor web, onde poderá ser acessado de qualquer navegador com acesso a internet.

#### 5. Visão Geral do Sistema

##### 5.1 Perspectiva do Sistema
O sistema tem como objetivo organizar a parte financeira e o gerenciamento de estoque permitindo assim um melhor controle.

##### 5.2 Suposições e Dependências
Para a utilização do sistema é suposto que a casa possua conexão com internet.

##### 5.3 Licenciamento e Instalação
Todas as tecnologias utilizadas durante o desenvolvimento e utilização do sistema são **“open-source License”**

#### 6. Requisitos Funcionais do Sistema
Esta seção tem a função de informar de forma resumida todas as características e funcionalidades do sistema **#Revendedora**.

##### 6.1 Requisitos do Sistema

##### 6.1.1 Épicos.

* EP01 - Gerenciar usuário
* EP02 - Administrar produto
* EP03 - Selecionar empresa
* EP04 - Administrar Carrinho

|id|Ação|Descrição|Escopo|Critério de sucesso|
|:----:|:------:|:---------:|:---------:|:---------:|
|EP01|Gerenciar usuário|Para utilizador do sistema que deseja se cadastrar, visualizar editar e excluir suas informações |Criar,remover,atualizar e visualização dos dados na tela| Cadastro de todos os usuários com sucesso.|
|EP02|Administrar produto|Para utilizador do sistema que deseja cadastrar, visualizar editar e excluir novos produtos com os atributos necessários |Criar,remover,atualizar e visualizar dos dados na tela | Cadastro de todos os produtos com sucesso.|
|EP03|Administrar Empresa|Para utilizador do sistema visualize as empresas afim de que se possa interagir com os seus catálogos | visualizar dos dados na tela contendo o nome das empresas | Empresa seja selecionada com sucesso.|
|EP04|Administrar Carrinho|Para utilizador do sistema que deseja cadastrar, visualizar editar e excluir produtos de que foram adquiridos pelo cliente |carrinho de compras apresentando e visualizando os dados na tela contendo os itens associados a um cliente |Carrinho de compras atualizado com sucesso.|

##### 6.1.2. Features

#### EP01 Gerenciar usuário
* F01 - Manter usuário
* F02 - Manter administrador
* F03 - Autenticação do usuário

#### EP02 - Administrar produto
* EP02 F01 - Manter produto
* EP02 F02  - Manter catalogo

#### EP03 - Selecionar empresa
* EP03 F01 - Manter empresa
* EP03 F02 - Manter catalogo

#### EP04 - Administrar Carrinho

* EP04 F02 - Carrinho de compras
* EP04 F03 - Manter registros de produtos


| Épico Associado | Id | Feature | Utilização |
|:----:|:------:|:---------:|:-----:|
|EP01 Gerenciar usuário|F01|Manter Usuário|Criação, edição, exclusão e visualização de dados do usuario.|
|EP01 Gerenciar usuário|F02|Manter Administrador|Criação, edição, exclusão e visualização de dados de usuario do sistema.|
|EP01 Gerenciar usuário|F03|Autenticação do usuário|login, logoff.|
|EP02 Administrar produto|F01|Manter produto|Criação, edição, exclusão, visualização e pesquisa de produtos|
|EP02 Administrar produto|F02|Manter catalogo|Criação, edição, exclusão e visualização de dados do catalogo.|
|EP03 - Selecionar empresa|F01|Manter empresa|Criação, edição, exclusão, visualização e pesquisa de dados do usuario.|
|EP03 - Selecionar empresa|F02|Manter catalogo|visualização e seleção de dados da empresa.|
|EP04 - Administrar Carrinho|F01|Carrinho de compras| adição, exclusão e visualização de produtos no carrinho de compras do cliente.|
|EP04 - Administrar Carrinho|F02|Manter registros de produtos|mantem informações sobre as vendas dos produtos assim como visualiza diversos relatórios|


#### 7. Requisitos Não Funcionais do Sistema
Vide especificadões suplementares.
