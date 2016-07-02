O projeto permite que o usuário crie figuras geométricas centradas em um ponto do plano cartesiano (x,y) e cujas medidas sejam especificadas. Pode-se desenhar as figura com o método draw() e redimensioná-las com o método resizeByPercentage(). Ao redimensionar uma figura é possível ainda redimensionar todas as demais figuras de mesmo formato.  
A interface **IDrawing** possui um único método draw() e é implementada pelas classes **DrawingGreen** e **DrawingRed**.  
A classe **Shape** é abstrata e usa a classe **IDrawing**. Possui um método próprio resizeByPercentage(), além do método draw(). A funcionalidade da classe concreta (a classe Shape) é independente da implementação das interfaces, o que caracteriza um _Bridge Pattern_.  
As classes **SquareShape** e **CircleShape** extendem a classe **Shape**. Dois objetos que representam figuras geométricas de mesmo formato se "comunicam" entre si usando uma classe mediadora (**Mediator**). Assim, por exemplo, quando o lado de um quadrado é alterado pode-se escolher em alterar o lado de todos os outros quadrados já adicionados na mesma proporção. Isto caracteriza um _Mediator Pattern_.  
O cliente (no caso a classe de testes **JUnitTest**) utiliza as classes Shape e IDrawing sem ter o conhecimento de como estas são criadas. Isto é possível utilizando-se as classes ShapeFactory (que cria um objeto do tipo Shape) e ColorFactory (que cria um objeto do tipo IDrwaing). Esta propriedade caracteriza um _Factory Pattern_.

A figura abaixo é um fluxograma que mostra como as classes foram organizadas de modo a implementar os padrões do tipo Bridge, Mediator e Factory.

![](http://i.imgur.com/wX3aqAP.png)

A figura a seguir mostra o resultado dos testes.

![](http://i.imgur.com/7j4Te48.png)