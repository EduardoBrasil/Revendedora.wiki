## Engenharia de Requisitos


# 1. Levantamento/Elicitação
O levantamento dos requisitos é parte fundamental de qualquer projeto sério de desenvolvimento de software, pois pode ser um fator determinante para o sucesso ou fracasso do projeto.
Neste momento a equipe responsável inicia o contato com o cliente visando entender o problema a ser solucionado bem como todas as necessidades do cliente.
O planejamento da forma como serão conduzidas as reuniões com o cliente e a definição de quais técnicas serão aplicadas nas mesmas são essenciais para a corretude dos requisitos levantados.

As técnicas definidas para auxiliar no contexto deste projeto foram:

* **5W2H:**
1. **_What_:** 
O que é o problema a ser resolvido? 
Determina quais são as fronteiras do problema.
O que pode impedir o desenvolvimento da solução?
Determina os riscos envolvidos no projeto.
2. **_Where_:**
Onde é o problema?
Determina o contexto ou o domínio do problema.
3. **_Who_:**
De quem é o problema?
Determina os _stakeholders_.
4. **_Why_:**
Por que ele precisa ser resolvido?
Determina os objetivos dos _stakeholdres_.
5. **_When_:**
Quando ele precisa ser resolvido?
Determina algumas limitações.
6. **_How_:**
Como isso vai ajudar?
Determina os cenários.
7. **_How much_:**
Quanto isso vai custar?
Determina o custo.

* **Observação:**
A observação consiste em entrar no mundo dos _stakeholders_ e ver como é o problema e como ele afeta seu uso de maneira real. Essa técnica tem o benefício de coletar informações que poderiam ter passado desapercebidas por algum motivo em outras técnicas por distração ou conhecimento tácito do entrevistado. Uma forma ainda mais forte de observação é a introspecção, quando se vive a experiência real do _stakeholder_. No caso, tem-se a vantagem de o P.O ser um usuário direto da aplicação e utilizar essa técnica no dia a dia.

* **Prototipagem**: Será implementada de forma rápida um subconjunto de funcionalidades para que o cliente possa validar de formar mais visual as características de interface do produto e assim diminuir riscos na construção do sistema. O usuário também poderá validar algum requisitos de desempenho da ferramenta e também será possível analisar a usabilidade do sistema (quantos erros o usuário comete no meio do caminho até cumprir seu objetivo). A escolha da prototipagem se deu para conseguir resolver alto grau de incerteza  e um feedback rápido do cliente, para que o time possa de adaptar rapidamente às mudanças.


# 2. Modelagem
A modelagem de requisitos serve para transformar o contexto real em uma representação simples e visual. Um grande problema de não realizar a modelagem é o não entendimento das necessidades e o consequente atraso na hora da codificação e adiamento das entregas. Ao se modelar um software é identificado o que o sistema irá fazer e qual o seu fluxo de dados. Como o método de desenvolvimento será Orientado a Objetos (OO), decidiu-se utilizar a linguagem gráfica da UML. Abaixo serão definidos quais modelagens serão utilizadas para facilitar a visão da estrutura do sistema a ser elaborado.  

### Diagramas estruturais   
 
- **Diagramas de pacote**: O diagrama de pacotes será utilizado principalmente por ele organizar os modelos e dar uma visão de agrupamentos lógicos do sistema. Este diagrama ilustrará a arquitetura do sistema, o agrupamento das classes e o relacionamento com outros pacotes através da dependência existente entre eles.

- **Diagramas de classe**: Os diagramas de classe serão utilizados para dar um visão de todas as classes que o sistema terá e qual a relação de uma classe com outra. O método de desenvolvimento deste trabalho será orientado a objetos e por isso escolheu-se o diagrama de classes, pois ele consegue modelar as estruturas das classes que servem de modelo para os objetos. Este diagrama é a base para a criação do diagrama de sequência, que também será utilizados no projeto e será explicado o seu uso mais abaixo.

  
O grupo decidiu modelar os artefatos citados acima para auxilar na visão da arquitetura do sistema e consequentemente facilitar o processo de desenvolvimento. Outra justificativa para a escolha dos artefatos é que os mesmos sejam entregues ao cliente após o término do projeto, pois agregam valor para a Fábrica de software, caso desejem melhorar alguma característica do sistema, terão a estrutura do sistema para auxiliar no entendimento e desenvolvimento.


# 3. Análise

**Só é possível analisar um requisito de software se ele for conhecido, por isso a análise vem após a elicitação (levantamento e entendimento) e a modelagem (representação de uma forma mais simples e visual).**    

O PO do produto deve se reunir com o grupo sempre que forem levantados novos requisitos para verificarem se existe conformidade ou não conformidade dos requisitos e qual será a posição e as dependências do novo requisito gerado no contexto geral da ferramenta que está em desenvolvimento corrente.  

# 4. Rastreabilidade

Os requisitos foram divididos entre épicos e features.

Épicos

* EP1 - Gerenciar usuário
* EP2 - Administrar produto
* EP3 - Escolher empresa
* EP4 - Selecionar produto

Features


* EP01 F01 - Manter usuário
* EP01 F02 - Manter administrador
* EP01 F03 - Autenticação do usuário


* EP02 F01 - Manter produto
* E02 F02  - Manter categoria


* EP03 F01 - Manter empresa
* EP03 F02 - Manter catalogo


* EP04 F01 - Manter produto
* EP04 F02 - Carrinho de compras
* EP04 F03 - Manter registros de produtos

**A partir destes requisitos foi montado um quadro de rastreabilidade dos requisitos**


![Tabela de rastreabilidade](https://i.imgur.com/Y558YgF.png)