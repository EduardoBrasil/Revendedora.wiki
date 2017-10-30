# Introdução

Este Framework tem como intuito facilitar a criação de softwares de gestão de estoque de empresas de cosméticos ou moda, como a utilização de criação de empresas concretas com catálogos, tipos de categorias e produtos.


Algumas especificações para a criação deste framework foram retirados do documento de [_requisitos_](https://github.com/EduardoBrasil/Revendedora/wiki/Requisitos-do-Projeto) juntamente com observações e conhecimento acerca do contexto de moda levou a encontrar similaridades a cerca da gestão de estoque. 

![Imgur](https://i.imgur.com/kqTQYmv.png?1)


## Tipo Framework

Este framework se caracteriza do tipo _gray-box_ pois possibilita estender funcionalidades através de subclasses através de override dos métodos

* _Framework de aplicação empresarial_  

![Imgur](https://i.imgur.com/LltTuoj.png?1)

Retirado de: [_link_](http://www.dsc.ufcg.edu.br/~jacques/cursos/map/html/frame/tipos.htm)

Aplicar o padrão Builder para criação de um usuário especifico. 
definir que os 3 tipos de usuário tenham diferentes níveis de acesso ao banco. 

Aplicar o padrão proxy a fim de gerar relátorios e realizar armazenamento em cache, para evitar uma sobrecarga desnecessária no servidor da aplicação
O padrão proxy também foi utilizado para gerar relatórios e armazenar em cache, diminuindo a sobrecarga do servidor da aplicação


