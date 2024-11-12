## O que é?

É um problema que ocorre quando um atributo temporário de uma classe é usado somente em determinada circunstância.

## Como ocorre?

Ocorre quando uma variável que deve ser definida dentro do escopo de um método é definida no escopo da classe.

## Qual o problema?

Isso viola o princípio de ocultação de informações (information hiding principle), pois todos os métodos da classe terão acesso a essa variável, quando apenas um método precisa dela.

## Exemplo:

Abaixo temos um exemplo de um campo temporário chamado desconto_temp na classe "Pedido" que só é usado para armazenar temporariamente o valor total com desconto e que todos os métodos tem acesso a ele, quando só um precisaria.

```java
public class Pedido {

    private double valor;
    private double desconto_temp;

    public Pedido(double valor) {
        this.valor = valor;
    }

    public double getValor() {
        return this.valor;
    }

    public void aplicarDesconto(double porcentagem) {
        desconto_temp = (valor * porcentagem) / 100;
    }

    public double calcularTotalComDesconto() {
        return valor - desconto_temp;
    }
}

public class App {

    public static void main(String[] args) throws Exception {
        Pedido pedido = new Pedido(122.0);
        pedido.aplicarDesconto(45);
        System.out.println(
            "Total com desconto: " + pedido.calcularTotalComDesconto()
        );
    }
}
```

## Solução

Após a refatoração, foi usado o método **"Extract class"**, [https://refactoring.guru/extract-class](https://refactoring.guru/extract-class), para extrair os campos temporarios e códigos relacionados para uma classe separada específica para esta função chamada "CalculaTotalComDesconto".

```java
public class CalculaTotalComDesconto {

    private double valor;

    public CalculaTotalComDesconto(Pedido pedido) {
        this.valor = pedido.getValor();
    }

    public double calcula(double porcentagem) {
        return valor - ((valor * porcentagem) / 100);
    }
}

public class Pedido {

    private double valor;

    public Pedido(double valor) {
        this.valor = valor;
    }

    public double getValor() {
        return this.valor;
    }

    public double calcularTotalComDesconto(double porcentagem) {
        return new CalculaTotalComDesconto(this).calcula(porcentagem);
    }
}

public class App {

    public static void main(String[] args) throws Exception {
        Pedido pedido = new Pedido(122.0);
        System.out.println(
            "Total com desconto: " + pedido.calcularTotalComDesconto(45)
        );
    }
}
```