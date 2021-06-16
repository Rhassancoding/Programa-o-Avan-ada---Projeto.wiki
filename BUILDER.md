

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
 





### Sobre: a implementação do Padrão: A Classe GameQuiz (sento esta a main) irá implementar os métodos assim criados na interface Jogador.  Assim, referências e comandos podem ser iniciados com esses métodos implementados na Classe GameQuiz.


