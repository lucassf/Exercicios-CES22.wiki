O código da calculadora (desenvolvida no primeiro exercício) foi alterado de modo a incluir encapsulamento de métodos e variáveis e tratamento de exceções. Duas novas classes foram criadas: 'WrongInputException' que extende 'Exception' e é responsável por mostrar uma mensagem de erro quando a entrada do usuário é inválida; e 'InputHandler' que trata esta excessão. A classe 'Calculator' (vide abaixo) foi modificada para verificar se ocorre uma divisão por zero (a parte do código alterada possui comentário).
```java
class Calculator {

    //Variáveis foram encapsuladas
    private double a;
    private char operation;

    public Calculator() {
        clear();
    }

    public void clear() {
        a = 0;
        operation = '+';
    }

    public void add() {
        operation = '+';
    }

    public void subtract() {
        operation = '-';
    }

    public void multiply() {
        operation = '*';
    }

    public void divide() {
        operation = '/';
    }

    public void changeNum(double b) throws IllegalArgumentException {
        double u = operationAns(b);
        a = u; //'a' será alterada somente se não ocorreu uma excessão
    }

    public double getAns() {
        return a;
    }

    private double operationAns(double b) throws IllegalArgumentException {
        double ret = 0;
        if (operation == '+') {
            ret = a + b;
        } else if (operation == '-') {
            ret = a - b;
        } else if (operation == '*') {
            ret = a * b;
        } else if (operation == '/') {
            //Verifica se houve divisão por zero
            if (b == 0) {
                throw new IllegalArgumentException("\nErro: Divisão por zero\n");
            } else {
                ret = a / b;
            }
        }
        return ret;
    }
}
```
O modo como o usuário entra com os comandos não será mais controlado pela classe 'Main' e sim por 'InputHandler'. Abaixo encontram-se a implementação desta classe e de 'WrongInputException'.
```java
import java.util.Scanner;

class WrongInputException extends Exception {

    String message;

    WrongInputException(String a) {
        message = a;
    }

    @Override
    public String getMessage() {
        return message;
    }
}

class InputHandler {

    private String input;
    private char[] valid;//Contem os caracteres válidos de entrada.
    private Scanner sc;

    public InputHandler() {
        sc = new Scanner(System.in);
        input = "";
        valid = new char[]{'c', 's', '+', '-', '*', 'x', '/', '='};
    }

    //A leitura da entrada agora é controlada por este método
    public void setInput() {
        if (sc.hasNext()) {
            input = sc.nextLine();
        }
    }

    //Caso seja válida a entrada, o método a retorna. Senão, ocorre uma exceção.
    public String getInput() throws WrongInputException {
        VerifyInput();
        return input;
    }

    //Verifica se a entrada é válida.
    private void VerifyInput() throws WrongInputException {
        boolean isvalid = false;
        for (char a : valid) {
            if (input.equals(String.valueOf(a))) {
                isvalid = true;
            }
        }
        if (!isvalid) {
            try {
                double b;
                b = Integer.parseInt(input);
                isvalid = true;
            } catch (NumberFormatException e) {
                isvalid = false;
            }
        }
        if (!isvalid) {
            throw new WrongInputException("\nErro: Entrada inválida\n");
        }
    }
}
```
A classe 'Main' além da modificação supracitada, também tratará as duas possíveis exceções: entrada inválida e divisão por zero.
```java
public class Exercicio4 {

    private static Calculator calculator;

    private static boolean exit;
    private static String input;
    private static InputHandler inputhandler;

    public static void main(String args[]) {
        calculator = new Calculator();
        inputhandler = new InputHandler();
        exit = false;
        System.out.println("Calculadora simples ver.0.1\n");
        while (!exit) {
            inputhandler.setInput();//Entrada controlada pelo InputHandler
            try {
                input = inputhandler.getInput();
                char c = input.charAt(0);
                if (c == 's') {
                    exit = true;
                } else if (c == '+') {
                    calculator.add();
                } else if (c == '-') {
                    calculator.subtract();
                } else if (c == '*' || c == 'x') {
                    calculator.multiply();
                } else if (c == '/') {
                    calculator.divide();
                } else if (c == '=') {
                    System.out.println(calculator.getAns());
                } else if (c == 'c') {
                    calculator.clear();
                } else {
                    calculator.changeNum(Integer.parseInt(input));
                }
            }//Tratamento das excessões
            catch (WrongInputException e) {
                System.out.println(e.getMessage());
            }catch (IllegalArgumentException e) {
                System.out.println(e.getMessage());
            }
        }
    }
}
```
Ex.:  
##Entrada#
    2
    +
    3
    =
    3+2=
    test
    C
    S
    c
    4.32
    4,32
    2
    /
    0
    1
    =
    s
##Saída#

    5.0
    Erro: Entrada inválida
    Erro: Entrada inválida
    Erro: Entrada inválida
    Erro: Entrada inválida
    Erro: Entrada inválida
    Erro: Entrada inválida
    Erro: Divisão por zero
    2.0