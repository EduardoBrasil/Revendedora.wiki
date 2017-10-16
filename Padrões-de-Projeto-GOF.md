# Padrões de Projeto

## Padrões GOF

Este documento tem como finalidade apresentar os padrões de projetos utilizados neste software, e os mesmos serão apresentados da seguinte forma:

* Problema - Problema existente 

* Padrão - Padrão que pode solucionar o problema

* Solução Proposta - Como aquele padrão resolverá o problema existente

### Padrões utilizados

| Problema | Padrão | Solução Proposta |
|:----:|:------:|:---------:|
|Criação de várias Empresas de revenda|Factory Method|Utilização do Factory Method para a criação das empresas concretas|
|adição de catalogo com diversas categorias| Composite | Montagem de um CompositeCatalog para iterar sobre essas lista de categorias de produtos.
|Criação de Relatórios distintos|Strategy|Utilização do Strategy para a criação de relatórios com formato distintos.| 


### FactoryMethod

* Padrão Criacional Factory Method
![FactoryMethod](https://i.imgur.com/UiiqZTk.png)

### Composite

* Padrão Estrutural Composite
![Imgur](https://i.imgur.com/YqMxFoG.png)
 
### Strategy

* Padrão Estrutural Strategy
![Strategy](https://i.imgur.com/4oaP8Bd.png)