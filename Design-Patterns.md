O projeto permite que o usuário crie figuras geométricas centradas em um ponto do plano cartesiano (x,y) e cujas medidas sejam especificadas. Pode-se desenhar as figura com o método draw() e redimensioná-las com o método resizeByPercentage(). Ao redimensionar uma figura é possível ainda redimensionar todas as demais figuras de mesmo formato.  
A interface **IDrawing** possui um único método draw() e é implementada pelas classes **DrawingGreen** e **DrawingRed**.  
A classe **Shape** é abstrata e usa a classe **IDrawing**. Possui um método próprio resizeByPercentage(), além do método draw(). A funcionalidade da classe concreta (a classe Shape) é independente da implementação das interfaces, o que caracteriza um _Bridge Pattern_.  
As classes **SquareShape** e **CircleShape** extendem a classe **Shape**. Dois objetos que representam figuras geométricas de mesmo formato se "comunicam" entre si usando uma classe mediadora (**Mediator**). Assim, por exemplo, quando o lado de um quadrado é alterado pode-se escolher em alterar o lado de todos os outros quadrados já adicionados na mesma proporção. Isto caracteriza um _Mediator Pattern_.  
O cliente (no caso a classe de testes **JUnitTest**) utiliza as classes Shape e IDrawing sem ter o conhecimento de como estas são criadas. Isto é possível utilizando-se as classes ShapeFactory (que cria um objeto do tipo Shape) e ColorFactory (que cria um objeto do tipo IDrwaing). Esta propriedade caracteriza um _Factory Pattern_.

A figura abaixo é um fluxograma que mostra como as classes foram organizadas de modo a implementar os padrões do tipo Bridge, Mediator e Factory.

![](http://i.imgur.com/wX3aqAP.png)

Foram realizados dois testes: para verificar a funcionalidade do método draw(); verificar a funcionalidade do método resizeByPercentage(). A classe de testes é mostrada abaixo.
  
    static ColorFactory cf;
    static ShapeFactory sf;
    
    static Shape s1, s2, s3, s4, s5;
    
    public JUnitTest() {
    }
    
    @BeforeClass
    public static void setUpClass() {
        sf = new ShapeFactory();
        cf = new ColorFactory();
        s1 = sf.getShape(5, 6, 12, cf.getColor("Green"), "Square");
        s2 = sf.getShape(8, 14, 16, cf.getColor("Red"), "Square");
        s3 = sf.getShape(0, -3, 4, cf.getColor("Green"), "Circle");
        s4 = sf.getShape(4, 12, 9, cf.getColor("Red"), "Circle");
        s5 = sf.getShape(-3, -6, 1, cf.getColor("Green"), "Circle");
    }
    
    @Test
    public void BridgeAndFactoryTest(){
       System.out.println("\nBridge and Factory patterns Test\n");
       s1.draw();
       s2.draw();
       s3.draw();
       s4.draw();
       s5.draw();
    }
    
    @Test
    public void MediatorTest(){
        System.out.println("\nMediator pattern Test\n");
        s1.resizeByPercentage(50,false);
        s2.resizeByPercentage(50,true);
        s3.resizeByPercentage(100, false);
        s4.resizeByPercentage(-50, true);
        s5.resizeByPercentage(30, true);
    }


A figura a seguir mostra o resultado dos testes.

![](http://i.imgur.com/7j4Te48.png)

Vídeo no youtube mostrando o programa em funcionamento: https://youtu.be/I2m_9bMG6ps