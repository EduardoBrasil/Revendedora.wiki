1.  Introdução

##1.1. Finalidade

<p align="justify">Neste documento serão apresentadas as principais características da arquitetura do software Revendedora, afim de permitir esclarecer como será modelada a arquitetura do sistema. Cada tópico irá explicar e formalizar as decisões com base nos requisitos do sistema.</p>

##1.2. Escopo

<p align="justify">Este documento de arquitetura de software se destina ao software Revendedora, sistema desenvolvido por alunos da disciplina de Desenho de Software da Faculdade Gama.</p>

##1.3. Visão geral

<p align="justify">O documento é apresentado em uma serie de visão arquiteturais: Visão caso de uso, visão lógica e visão de implementação.</p>

#2. Representação Arquitetural

<p align="justify">A arquitetura será a MVC (Model-View-Controller) adaptada , onde também terá um banco de dados Local. Utilizando essa arquitetura o projeto do software será padronizado.</p>

<p align="justify">No MVC  existem as seguintes camadas:</p>

* <p align="justify">Controller que é a camada responsável por interpretar as entradas fornecidas pelo usuário através da interface do sistema (View), mapeando-as em comandos que serão enviados para atualização e/ou busca de dados na  Model, e estes comandos podem ser utilizados para visualização (View) e uma possível alteração necessária.</p>

* <p align="justify">View é a camada responsável por toda a interação com o usuário.</p>

* <p align="justify">Model que é a camada que gerencia os dados, responde as perguntas sobre seus estados e dados, e responde instruções para mudança de estado. A camada Model também é a responsável por modelar e gerenciar os dados referentes ao problema que se está tentando resolver.</p>

* <p align="justify">A camada DAO é utilizada para se fazer requisições para a Controller a fim de atualizar as alterações da model na base de dados ou repassar informações da base de dados para alguma camada solicitante, e também é utilizada por gravar transmitir dadospara atualização do banco de dados local.</p>

<p align="justify">As relações entre as camadas está descrita na figura 1.</p>

[COLOCAR AQUI FIGURA ARQUITETURA]*********


#3. Metas e Restrições de Arquitetura

<p align="justify">O sistema será funcional para PC, o ambiente de desenvolvimento utilizado será o Linux Ubuntu 14.05, neste ambiente será utilizado a linguagem de programação Rails e a linguagem de marcação XML. Como o aplicativo terá funcionalidades <i>offline</i> será implementado um banco de dados local utilizando o SQLite. 

<p align="justify">Com a utilização do padrão MVC existe uma maior organização no momento do desenvolvimento, por ser uma equipe formada por vários membros é importante que todos sigam um padrão de desenvolvimento, permitindo que todos possam ter conhecimento pleno do que está sendo elaborado e facilitando a manutenção do sistema por qualquer membro desenvolvedor.</p>

#4. Visão de Casos de Uso

##4.1. Atores

[INSERIR AQUI ATORES]

##4.2. Diagrama de Casos de Uso

[INSERIR AQUI DIAGRAMA DE CASOS DE USO]

##4.3. Descrição dos Casos de Uso

<p align="justify">A seguir são apresentadas as descrições dos casos de uso do sistema:</p>


#5. Visão lógica

<p align="justify">A visão lógica do aplicativo será distribuída em 4 pacotes principais sendo eles os pacotes Model, DAO, Controller e View.</p>

<p align="justify">Na Model estará a representação das entidades que compõem o sistema, como:</p>
* classes que irão representar o usuário;
* entidade projeto de lei; 
* entidade segmento;

<p align="justify">Na View estarão as classes responsáveis pelos formulários, que são as camadas responsáveis pela interação com os usuários, lá estarão as classes responsáveis pelas telas de registro, login, resultado da pesquisa, informação e filtragem.</p>

<p align="justify">Na Controller estão as classe responsáveis por estabelecer as comunicações entre a interface do aplicativo(View), o pacote Model e o pacote DAO gerenciando os registros, as filtragens, os comentários e as avaliações dos segmentos. </p>

<p align="justify">Na DAO estará as classes responsáveis por fazer a comunicação entre a aplicação e o banco de dados/API.</p>

<p align="justify">Então o usuário irá fazer solicitações ao aplicativo, as solicitações são recebidas pela View, processadas pela Controller que é o intermediário entre a View e a Model, a Model tenta a criação do objeto requirido, caso ele seja instanciado corretamente a Controller entra em contato com a DAO para efetivar as alterações da Model na base de dados do sistema.</p>

##5.1. Visão Geral

###5.1.2. Diagrama de pacotes

[COLOCAR AQUI OS PACOTES]

##5.2. Visão de implementação

<p align="justify">Representando a camada View, existe o pacote View. Esta é a camada de apresentação, nela irão ficar os arquivos referentes à parte visual do projeto, que são os arquivos XML, as classes Activities e as classes Fragments. Embora as classes Activities tenham características tanto de View quanto de Controller a trataremos como View pois as Activities cuidam de toda a interação da aplicação com o usuário, ou seja, como o XML será renderizado pela aplicação, como por exemplo: No caso de uma interação de um usuário clicar em um botão e acontecer uma ação na tela do usuário, toda a parte de ouvidores de botão e apresentação de dados na tela é controlada pela Activity.</p>

<p align="justify">Representando a camada Model, existe o pacote Model. Na Model é onde se faz a entrada, leitura e validação de dados do sistema.</p>

<p align="justify">A camada Controller deverá ficar dentro do pacote Controller. Ela é responsável por fazer a interação entre as Views, Model e DAO.</p>

<p align="justify">A camada DAO será responsável pela comunicação entre a API REST/Banco local e a controller. A API é responsável pela comunicação com o banco, através de uma requisição GET ou POST, solicitada por um dos componentes da DAO. O resultado desta solicitação é capturado por um componente da DAO e repassado para as camadas solicitantes.</p>

###5.2.1. Diagrama de classe

[DIAGRAMA DE CLASSE]

###5.2.2. Banco de dados

[COLOCAR AQUI O MER E O DER ]