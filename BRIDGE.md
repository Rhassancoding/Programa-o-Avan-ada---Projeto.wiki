Diagrama de Classes:

![](https://github.com/Rhassancoding/Programa-o-Avan-ada---Projeto/blob/Principal/imagem_2021-06-16_162130.png)

Primeiro, em relação a interface e classe "Jogador", nela é atribuída "Apelido e "Idade", onde a iniciar o GameQuiz, será apresentado ao Jogador uma tela para preencher com seus respectivos dados. 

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

Com o programa executado, o método vai permitir que o jogador escolha o nível e tema, digitando o número correspondente para poder iniciar o questionário de perguntas.


O retorno deste método é armazenado na Classe "Estrutura", mas que posteriormente vai ser estendida pela principal: Perguntas




           



