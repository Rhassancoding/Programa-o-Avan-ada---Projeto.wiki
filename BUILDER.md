

***Código Referente ao Padrão:***
### Interface Jogador
>package com.mycompany.gamequiz.x;

>public interface Jogador {

>    public void Apelido();

>    public void Genero();
   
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



## [Diagrama do Padrão:](https://viewer.diagrams.net/?highlight=0000ff&edit=_blank&layers=1&nav=1&title=PADR%C3%83O%20BUILDER#R7VjbbuM2EP0aA9uHBJRk%2BfJoy9lbvW1ao2j3kZHGEjeUKFD0LV%2FfoUTdLDt2HGcXCyxiBObRDEXNOXOxeo4Xbz9ImkZfRAC8Z5Ng23NmPdseEwv%2Fa2BXAG7fAKFkQQE1gAV7AgMSg65YAFnLUAnBFUvboC%2BSBHzVwqiUYtM2WwrevmtKQ%2BgAC5%2FyLvovC1RUoCN7WOMfgYVReWdrMC6uxLQ0Nk%2BSRTQQmwbk3PUcTwqhim%2Fx1gOuY1fGpfB7f%2BRqdTAJiTrHYfD7wx%2F%2FeOTPNZmPgo%2FxzVJ4dzd2scua8pV54E%2BJArmkPiA8XTEegDTnV7syKNmGxZwmuJouRaIW5grBtR%2Bhy5zuxEofKlPUfyxX00hI9oT2lOMlCwG8LJXh3B60LBba0%2BwpIUOb%2B%2FJJrT3oC922DOc0U%2BVpBOc0zdhDfj7tGFMZsmQqlBJx6SVWSQCBWWWPoPzILPTTeYILmT%2B343r6Lz%2B4FI%2FQuELIYOCOtAfjvIHblkcmLuImziAVbI8SaFWywHQCEYOSOzQxDs7IKMmkktU3600tTGtssKghyuHI5IPJhbDaupYLfjGKeYF6nI561gIdbDJJgbNAvPuth7TajkWqCDRUhJFQnVgmopBVI4wGopyFCS45LLWbDiXDPJ0YWIlUb5ZSnyXhPLeZ9WvkbxMODQn0XfI8FyMWBJDkIlBU0YdKx6lgicrj5U7xg1H1yK3bc%2FHgHq6teo0fbS5RKAk%2BC2U5m4Ai3IAW4nnUH8%2FOrh4M%2Fzq059Bf2l2d%2Fv5h%2Bj27N8FjkE8BDUBL4BfvV%2BXdtX8w74MO7x9oDH%2Bt2JP2jFMOMegg2uSzCLHpPdtAvkv1bTUa5zrl2LLb5dgm3XJcYS1eSvDqxIyO1eMTqRipuG7JL8tKH%2FS8cCAvY8wwfZvpJmIKFqmeKJzZBofEy0i%2FPJsGz9K4x%2BK4S%2BLoIIdvROG4Q2GHNEiCiZ5sazICmkV5NK02mdceXyDoDMuXxb4RXfdAdEtMAqeKrdv3PBRyc4d7Xbxravttaod7nGViJX0wPs3BeW8bizy%2FD9aWEFRnH%2BSI7hpmprMcPe3w4F1qLRX71cqqwnm52KwD4kKKy3kee1skQpFQflejU38l11Xq1ols7Sdy7T0XukfnFt9AqZ0pxHSlRFuvsGXqP%2B1%2B65rV18aVWTnm54vdG43oF2ocg5jL6XR1LuRyyq6bM2cnw6vqz%2FCMkf5kEzm%2FOeS%2F2I6OX3rC0irJCsEc70%2Bv6Rknuryz1%2BUP%2FOg6OHy9VYMoX4z8hB3iSKS%2FTzOwBm0iHefCdrA%2FMXQ2OtIPrla0rdMCqGp0XjtrNficZhnz30oDyLTc6QJ%2BQ24JqZCveUkno1EJ1JU8X%2B2aq3uQDEOky8aMvEBXZxTW%2Fo%2FUn2PtFZJLxxFnT8idUnOleaRzn%2FZEcvoB7VdNMLis340W5vULZufufw%3D%3D)
 






   Sobre:Na qual a Classe Client sendo está a main irá implementar os métodos assim criados na interface Jogador
       Assim referências podem ser passadas!!!



