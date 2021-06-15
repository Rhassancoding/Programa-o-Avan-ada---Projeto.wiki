

***Código Referente ao Padrão:***
### Interface Jogador
>package com.mycompany.gamequiz.x;

>public interface Jogador {

>    public void Apelido();//criação do método

>    public void Genero();//criação do método
   
>}
  

***
### Classe Client

>package com.mycompany.gamequiz.x;

>import java.util.Scanner;

>public class Client implements  Jogador{
 
>        @Override

>    public void Apelido() {

>            System.out.println("\nEntre com um Apelido:\n");

>            Scanner in = new Scanner(System.in);

>            String apelido;

>          apelido =in.next();

>   }

>    @Override

>    public void Genero() {

>            System.out.println("\nEntre com um Genero:\n");

>            Scanner in = new Scanner(System.in);

>            String genero;

>           genero =in.next();

>    }











   OBS:Na qual a Classe Client sendo está a main irá implementar os métodos assim criados na interface Jogador
       Assim referências podem ser passadas!!!



