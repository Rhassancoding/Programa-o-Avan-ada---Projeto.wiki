

[APRESENTANDO O PROJETO - GAME QUIZ](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/wiki/APRESENTANDO-O-PROJETO----GAME-QUIZ)

# Descrição 

 Olá, tudo bem?
O nosso Game Quiz foi um projeto criado no intuito de divertir e desafiar o jogador a testar seus conhecimentos e capacidades no mundo Geek!
Com níveis de dificuldade que variam com a opção que o jogador deseja, o Game conta com perguntas referentes a cultura pop e a tecnologia, com o objetivo final de acertar o maior número de questões possível!


 O Game contém algumas funções: 

 * Escolher seu Apelido/user

 * idade

 * Escolha do tema

 * Escolha do nível de dificuldade*

 * Alternativas com 3 opções (1 correta)

* Pontuação máxima de 5pts para cada nível escolhido 



***


* Para a criação deste Projeto em Java, utilizamos os seguintes padrões:

 > Builder: Que é um padrão de projeto CRIACIONAL que permite a você construir objetos complexos passo a passo. O padrão permite que você produza diferentes tipos e representações de um objeto usando o mesmo código de construção.

 > Bridge: Que é um padrão de projeto ESTRUTURAL que permite que você divida uma classe grande ou um conjunto de classes intimamente ligadas em duas hierarquias separadas—abstração e implementação—que podem ser desenvolvidas independentemente umas das outras.

```       Cada padrão será explicado detalhadamente com a sua função no Projeto, todos em suas respectivas páginas disponível aqui na WIKI.```

#  Padrões utilizados no Nosso Projeto ***GameQuiz***
[Builder](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/wiki/construtor)
***Código Referente ao Padrão:***
### Interface Jogador:
>package com.mycompany.gamequiz.x;

>public interface Jogador {

>    public void Apelido();

>    public void Genero();
   
>}
  

***
### Classe GameQuiz:

>import java.util.Scanner;

>public class GameQuiz implements Jogador {

>@Override

>public void Apelido() {

>System.out.println("\nEntre com um Apelido:\n");

>Scanner in = new Scanner(System.in);

>String Apelido;

>Apelido = in.next();
>}

>@Override

>public void Idade() {

>System.out.println("\nDigite sua Idade:\n");

>Scanner in = new Scanner(System.in);

>int Idade;

>Idade = in.nextInt();
>}




![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/Untitled%20Diagram%20(1).png)
 





* Sobre: a implementação do Padrão: A Classe GameQuiz (sendo esta a main) irá implementar os métodos assim criados na interface Jogador.  Assim, referências e comandos podem ser iniciados com esses métodos implementados na Classe GameQuiz.



[Bridge](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/wiki/BRIDGE)
Diagrama de Classes:

![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/imagem_2021-06-16_181338.png)

Primeiro, em relação a interface "Jogador", nela é atribuída "Apelido e "Idade", onde ao iniciar o GameQuiz, será apresentado ao Jogador uma tela para preencher com seus respectivos dados. 

Demonstração no Game com interação do Usuário:

![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/imagem_2021-06-16_173138.png)

* Código:

![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/imagem_2021-06-16_173931.png)



* PERGUNTAS -> NÍVEL -> TEMA.

A classe Perguntas se divide (ou adiciona) mais duas: Níveis e Temas, como apresentado no Diagrama.

Níveis onde, obviamente, é responsável por apresentar ao jogador a dificuldade em que ele pretende iniciar o Game = Fácil, médio e Difícil.

Já a classe Temas, nada mais é do que utilizada para gerar ao jogador as escolha do tema preferido.

* Métodos

Em uma utilização mais manual, utilizamos métodos repetitivos para relacionar "Níveis" com "Temas" dentro da classe principal: GameQuiz

Exemplos: 

* PerguntaseasyTI ; PerguntaseasyGames ; PerguntaseasyFilmes.
          
* PerguntashardTI; PerguntashardGames  ; PerguntasHardHilmes


Demonstração no Game com a interação do método:

![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/imagem_2021-06-16_171507.png)


* Código Responsável:

![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/imagem_2021-06-16_180511.png)


[Mediator](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/wiki/Mediator)
