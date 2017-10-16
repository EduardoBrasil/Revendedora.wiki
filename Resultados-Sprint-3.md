## Histórico de Revisões

| Data | Versão | Descrição | Autor |
|:----:|:------:|:---------:|:-----:|
|15/10/2017|1.0|Criação do documento|Eduardo Brasil|
|15/10/2017|1.1|Registro das informações no documento|Eduardo Brasil|


### 1. Relato da Sprint

A Iteração da 3 Sprint se deu de forma que conseguisse encontrar uma solução para os problemas existentes com o padrão criacional Factory Method e o padrão estrutural Composite.
Entretanto não foi possível implementar com sucesso a feature,  F01 - Manter empresa, pois a modelagem do padrão factory method se encontrava incorreta levando assim a refatoração do código.

### Histórias Não Concluídas

* F01 - Manter empresa.

 pois a modelagem do padrão se encontrava de forma incorreta 

### 3. Diagrama de Classe
Diagrama de Classe modelado com os padrões factory method e composite.
**V1.4**
![](https://i.imgur.com/s0vBifT.jpg)

Foi verificado que o Factory method estava modelado incorretamente, foi criado mais uma versão do diagrama de classe.

**V1.5**
![](https://i.imgur.com/xm4xJ8H.jpg)


### 4. Retrospectiva da Sprint
| Pontos Positivos            | Pontos Negativos                | Pontos de Melhoria                                               |
|-----------------------------|---------------------------------|------------------------------------------------------------------|
|   Wiki organizada        |       Falta de interesse dos membros     |    Maior interesse                           |
|      Deninição do tema          |    Falha de comunicação        |       Melhor comunicação                        


#### 5. **GOF'S**

| Problema | Padrão | Solução Proposta |
|:----:|:------:|:---------:|
|Criação de várias Empresas de revenda|Factory Method|Utilização do Factory Method para a criação das empresas concretas|
|adição de catalogo com diversas categorias| Composite | Montagem de um CompositeCatalog para iterar sobre essas lista de categorias de produtos.

### FactoryMethod
![FactoryMethod](https://i.imgur.com/UiiqZTk.png)

### Composite
![Imgur](https://i.imgur.com/YqMxFoG.png)


### 7. Decisões e Comentários

A Feature  F01 - Manter empresa ficou como debito para a proxima Sprint