O início deste curso consiste em aprender a como criar classes e acessar e manipular as variáveis e métodos desta classe externamente.  
O primeiro programa criado se chama "Calculadora". Este consiste de duas classes: '[Main.java](https://github.com/lucassf/Exercicios-CES22/wiki/Classe-Main.java)', responsável pela comunicação usuário-máquina; e '[Calculator.java](https://github.com/lucassf/Exercicios-CES22/wiki/Classe-Calculator.java)', que realiza as operações matemáticas e guarda o resultado das operações. A interface é o próprio console e a entrada do usuário é feita com um comando por linha seguido da tecla ENTER. Os comandos válidos são:
- Número real
- Caracteres '+', '-', '*', 'x', '/': representam a operação a ser realizada
- Caractere '=': mostra na saída o número guardado na memória com uma casa decimal de precisão (o resultado das operações)
- Caractere 'c': limpa o número da memória e o iguala a 0
- Caractere 's': fecha o programa

Ex.:

##Entrada#

    =
    12
    +
    43
    -
    12
    =
    +
    32
    =
    c
    x
    75
    =
    s

##Saída#
    0.0  
    43.0  
    75.0  
    0.0  