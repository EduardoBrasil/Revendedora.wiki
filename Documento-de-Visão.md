# Documento de Visão

**Versão atual: 0.0**

### Histórico de Revisão

>  25 de Agosto de 2017 | 0.0 | Template, Introdução | **Augusto**
>
>  25 de Agosto de 2017 | 0.1 | Informação inicial | **André**

# Índice

1. [Introdução](#introdução)
2. [Descrição do Problema](#descrição-do-problema)
3. [Sentença de Posição do Produto](#sentença-de-posição-do-produto)
4. [Resumo dos Envolvidos](#resumo-dos-envolvidos)
5. [Resumo dos Usuários](#resumo-dos-usuários)
6. [Ambiente do Usuário](#ambiente-do-usuário)
7. [Alternativas e Concorrência](#alternativas-e-concorrência)
8. [Perspectiva do Produto](#perspectiva-do-produto)
9. [Suposições e Dependências](#suposições-e-dependências)
10. [Principais Requisitos](#principais-requisitos)
11. [Recursos do Produto](#recursos-do-produto)
12. [Referências Bibliográficas](#referências-bibliográficas)

# Introdução

[Clique aqui para voltar ao índice](#Índice)

A finalidade deste documento é coletar, analisar e definir as características e necessidades de alto nível do Sistema de Revenda de cosméticos e perfumaria desenvolvido na disciplina de Desenho de Software. Ele se concentra nos recursos necessários aos envolvidos e aos usuários-alvo e nas razões que levam a essas necessidades.

O Revendedora é um sistema que se concentra na capacidade do usuário final de controlar suas vendas de um ponto de vista financeiro e organizacional.

O usuário, como vendedor cadastrado no sistema, pode controlar o estoque de seus produtos, e ter o controle do seu fluxo de caixa, podendo gerar relatórios sobre o balanço financeiro e renda média.

# Posicionamento

## Descrição do Problema

[Clique aqui para voltar ao índice](#Índice)

|**O problema de** | Falta de controle financeiro como vendedor. |
| :---: | :---: |
| **Afeta** | principalmente o vendedor e os clientes que dependem deste. |
| **Cujo impacto é** | Dificuldade de manter uma certa constância de vendas que seja fiannceiramente saudável. |
| **Uma boa solução seria** | Construir um software que ajude o vendedor a ter controle sobre sua vida financeira. |

## Sentença de Posição do Produto

[Clique aqui para voltar ao índice](#Índice)

| **Para** | Revendedores de cosméticos |
| :---: | :---: |
| **Que** | Quiserem gerenciar informações e atividades do contexto financeiro do seu negócio com facilidade e eficácia, |
| **O Sistema Revendedora** | É um software |
| **Que** | Gerencia estoque e balanço de caixa com alvo direcionado. |
| **Ao contrário de** | outros softwares que são de uso geral, |
| **Nosso produto** | Tem em mente o revendedor como um pequeno empresário, e leva em conta suas necessidades e dificuldades como revendedor de cosméticos. |

# Descrições dos Envolvidos e dos Usuários

## Resumo dos Envolvidos

[Clique aqui para voltar ao índice](#Índice)

|**Nome** | **Descrição** | **Responsabilidades** |
| :-----: | :-----------: | :-------------------: |
| André Bedran | Desenvolvedor | Programar e documentar características do sistema. |
| Augusto Moreno | Desenvolvedor, Analista de Métricas | Programar e documentar características do sistema. Controlar métricas relevantes ao projeto. |
| Daniel Telles | Desenvolvedor | Programar e documentar características do sistema. |
| Eduardo Brasil | Desenvolvedor, Analista de Requisitos | Programar e documentar características do sistema. Validar e levantar requisitos. |
| Guilherme | Desenvolvedor | Programar e documentar características do sistema. |
| Ygor | Desenvolvedor | Programar e documentar características do sistema. |


## Resumo dos Usuários

[Clique aqui para voltar ao índice](#Índice)

|**Nome** | **Responsabilidades** | **Envolvido** |
| :-----: | :-------------------: | :-----------: |


## Ambiente do Usuário

[Clique aqui para voltar ao índice](#Índice)



## Alternativas e Concorrência

[Clique aqui para voltar ao índice](#Índice)

### Principal Concorrente: NOME

DESCRIÇAO BASICA.

| Funcionalidades | **NOME** | **Revendedora** |
| :-------------: | :--------: | :------: |
| Funcionalidade | X | X |

# Visão Geral do Produto

## Perspectiva do Produto

[Clique aqui para voltar ao índice](#Índice)



## Suposições e Dependências

[Clique aqui para voltar ao índice](#Índice)

Requisitos mínimos do sistema:

* Máquina com sistema operacional Linux (DEV);
* Servidor baseado em nuvem com suporte a REST/SOAP API (PROD);
* Conexão a internet de banda-larga (DEV/TEST/PROD);

# Principais Requisitos

[Clique aqui para voltar ao índice](#Índice)

Aqui são abordadas brevemente descrições acerca dos recursos do software:

| **Identificador** | **Requisito** | **Depende de** | **Prioridade** |
| :---------------: | :-----------: | :------------: | :------------: |
| RF01 | O sistema deve permitir que a criação de um usuário | - | Alta |
| RF02 | O sistema deverá permitir que o usuário altere seus dados cadastrais | RF01 | Alta |
| RF03 | O sistema deverá permitir que o usuário delete sua conta | RF01 | Alta |
| RF04 | O sistema deverá permitir que o usuário visualize seus próprios dados | RF01 | Alta |
| RF05 | O sistema deverá permitir que o usuário faça login | RF01 | Alta |


# Recursos do Produto

[Clique aqui para voltar ao índice](#Índice)

* Controle de fluxo de caixa;
* MAIS;


## Referências Bibliográficas

[Clique aqui para voltar ao índice](#Índice)

> ADICIONAR CASO NECESSÁRIO.
