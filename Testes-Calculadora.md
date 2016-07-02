Foram criados testes para as classes InputHandler.java e Calculator.java para o projeto da calculadora. O pacote de testes contem no total três classes:  

**InputHandlerTest.java:** Criou-se uma lista de vetor de Strings para testes. Cada elemento da lista contem duas strings: a primeira representa o caractere a ser inserido na classe InputHandler pelo método setInput (ou ResetInput caso o caractere seja igual a 'c'); a segunda representa a resposta esperada após chamar o método getInput (depois de inserido o char).  
Criou-se somente um método com a anotação @test que itera sobre os os elementos da lista verificando se a resposta esperada é igual a obtida chamando-se o método getInput.

**CalculatorTest.java:** Realiza testes parametrizados, onde os parâmetros são respectivamente: um valor, a operação a ser realizada com este valor, e o resultado esperado.Fez-se 5 testes diferentes, sendo que todas as operações aritméticas foram testadas.

**TestSuite.java:** Suite que quando executado irá testar as duas classes acima descritas.

![](http://i.imgur.com/mQVZSDp.png)  
Resultado dos testes

Vídeo no youtube mostrando o programa em funcionamento: https://youtu.be/Q30B0-5h-RM
