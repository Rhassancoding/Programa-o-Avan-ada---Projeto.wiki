

[APRESENTANDO O PROJETO - GAME QUIZ](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/wiki/APRESENTANDO-O-PROJETO----GAME-QUIZ)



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
