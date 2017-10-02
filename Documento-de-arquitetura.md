<h1>#Revendedora</h1>

## **Documento de Arquitetura de Software**

### **Versão 1.0**

### Histórico da Revisão
Data|Versão|Descrição|Autor
-----|------|---------|-------
01/10/2017|1.0|Estruturação inicial do documento e finalização|Eduardo Lopes Brasil


### 1. Introdução         
#### 1.1 Finalidade    
Este artefato detalha a arquitetura utilizada no desenvolvimento do sistema <strong><em>#Revendedora</em></strong>. 

#### 1.2 Escopo 
Este documento trata da implementação arquitetura do #Revendedora com base nos diagramas <em>UML</em> diagramas de classe.  

#### 1.3 Referências     
[Documento de Arquitetura de Software (RUP)](http://www.wthreex.com/rup/process/artifact/ar_sadoc.htm)

#### 1.4 Visão Geral 

Esse documento está dividido nas seguintes seções: 

1. Introdução
2. Representação da Arquitetura
3. Restrição de Arquitetura e Metas 
5. Visão Lógica
6. Qualidade

### 2. Representação da Arquitetura

MVC padrão do Rails
![Arquitetura](http://i.imgur.com/BxSbwTs.png)

Na representação acima mostra o funcionamento da arquitetura MVC aplicada no _rails_, a qual segue os seguintes passos, usuário digita _http://exemplo.com/bem-vindo .

1. O _Browser_ faz uma solicitação para o _URL_ /bem-vindo, o pedido atinge o <em><strong>Rails router</strong></em>.
2. O _Router_ mapeia o URL para uma _Controller_, para a manipulação da solicitação.
3. O _Model_ retorna dados para a ação da _Controller_.
5. A _Controller_, passa os dados para a _View_.
6. A _View_ renderiza e retorna a página como HTML, de volta para o _Browser_.

### 3. Restrições de Arquitetura e Metas 
A arquitetura definida:

O sistema deverá ser desenvolvido usando _Ruby on Rails_, que é uma _framework_ escrito na linguagem _Ruby_ e baseado no padrão de arquitetura MVC (_Model-View-Controller_), como já citado neste documento.

Para a persistência de dados será utilizado o PostgreSQL, devido a sua praticidade e estabilidade.

### 5. Visão Lógica

O usuário interage com o sistema através da _view_, realizando alguma operação no sistema, a _view_ solicita a _controller_ a ação realizada, A _controller_ processa as informações por meio da  comunicação com a _model_ e o datavase, que por sua vez se comunica com o banco de dados, que por conseguinte repassa o resultado da operação solicitada para a _view_.

#### 5.1 Visão Geral    

Visão geral da arquitetura
![Visão geral](http://i.imgur.com/Hp4yBrN.png)

O sistema **#Revendedora** é uma aplicação web construída de acordo com o modelo de arquitetura **MVC** (_model-view-controller_).

1. A camada de _View_ é responsável pelo front-end, onde é estabelecida a comunicação entre o usuário e a aplicação. A comunicação acontece apenas com a _Controller_, através de requisições.

2. A camada _Controller_ trata da parte que processa cada ação do sistema, como por exemplo, requisições do usuário. Didaticamente, pode ser entendida como uma ponte de ligação entre a _Model_ e a_ View_, ou seja a _Controller_ interpreta os eventos que acontecem na camada _View_, e opera os dados que estão na _Model_ validando os mesmos, estabelecendo a comunicação com o database a qual fica com a responsabilidade de armazenar estes dados no banco de dados da aplicação.

2. A camada de _Model_ representa os dados da aplicação, basicamente na camada _Model_ ocorre o tratamento da escrita, validação e leitura dos dados. Estes dados devem estar descritos pelas regras de negócio do sistema. Assim a _Model_, armazena se necessário os dados no database, e se comunica com a _Controller_ quando houver necessidade de exibição, e a _Controller_ decidirar em qual view exibir os dados da _Model_ .

4. Router esta camada é nativa do _Rubi on Rails_, a qual reconhece URLs e direciona a uma _Controller_ especifica.
 
![Imgur](http://i.imgur.com/86NTVFj.png)
Representação da visão geral do PartiuFormar

#### 5.2 Pacotes de Design Significativos do Ponto de Vista da Arquitetura     

Aqui encontra-se uma representação visual dos pacotes presentes neste projeto:

![](http://i.imgur.com/2cmoh2R.png)

### 6. Visão de Implementação
#### 6.1 Model
Como pode ser observado no diagrama abaixo, utilizamos o padrão **Factory** para a criação de empresas concretas,fazendo facilmente termos novas instancias sem tanto impacto no código e realizando indireção ao retirarmos a responsabilidade da classe concreta jogando essa responsabilidade para a fabrica. 

Utilizou-se também o padrão **Composite** para criar um categoria composta de uma lista de produtos

Representação do Diagrama de classes da _Model_. 


![Imgur](https://i.imgur.com/a6oHdyx.jpg)


### 9. Tamanho e Desempenho               

O objetivo do **#Revendedora** é fazer com que o máximo de usuários consigam acessar o app no menor tempo possível. todavia, os fatores de desempenho dependem do servidor em que o app esteja hospedado

### 10. Qualidade   

Com a definição da arquitetura, houve uma independência proporcionada ao dividir em três partes principais a aplicação. O MVC também torna mais simples a manutenção do software, pois sua estrutura de arquivos torna fácil localizar trechos específicos de código, esse padrão arquitetural é a melhor solução para o modelo de aplicações web que propomos.