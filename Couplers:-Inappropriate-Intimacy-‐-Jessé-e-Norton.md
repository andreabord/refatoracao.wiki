## O que é?

É um problema em que classes interagem demais entre sí causando um alto acoplamento.

## Como ocorre?

Quando uma classe usa os atributos privados e métodos de outra classe de forma indevida.

## Qual o problema?

Deixa o código mais confuso e dificulta a manutenção, aumentando as chances de ocasionar erros.

## Exemplo:

Abaixo vemos que a classe "main" tem um método para calcular o total dos valores dos itens da classe ListaLigada<T> interagindo demasiadamente com a mesma e causando um alto acoplamento.

```java
public class ListaLigada<T> {

    private Noh<T> primeiroNoh;
    private Noh<T> ultimoNoh;
    private int tamanho;

    public ListaLigada() {
        this.primeiroNoh = null;
        this.ultimoNoh = null;
        this.tamanho = 0;
    }

    public T recuperar(int posicao) {
        Noh<T> noh = recuperarNoh(posicao);
        if (noh != null) {
            return noh.getElemento();
        }
        return null;
    }

    public int tamanho() {
        return this.tamanho;
    }

    private Noh<T> recuperarNoh(int posicao) {
        if (posicao >= tamanho() || posicao < 0) {
            throw new IllegalArgumentException(
                String.format("Posição %d inválida!", posicao)
            );
        }
        Noh<T> resultado = null;
        for (int i = 0; i <= posicao; i++) {
            if (i == 0) {
                resultado = this.primeiroNoh;
            } else {
                resultado = resultado.getProximo();
            }
        }
        return resultado;
    }
}

public class App {

    public static void main(String[] args) throws Exception {
        try {
            ListaLigada<Item> item = new ListaLigada<Item>();
            double total = total(item);
            System.out.println(
                "Valor total dos itens na Lista Ligada de compra 'item':" +
                total
            );
        } catch (Exception e) {
            System.out.println("Erro: " + e);
        }
    }

    public static double total(ListaLigada<Item> itemSource) {
        double total = 0;
        int x = 0;
        while (x < itemSource.tamanho()) {
            total =
                total +
                (itemSource.recuperar(x).getPreco() *
                    itemSource.recuperar(x).getQuantidade());
            x++;
        }
        return total;
    }
}
```

## Solução

Para refatoração, usamos os métodos [Move Method](https://refactoring.guru/move-method) e [Move Field](https://refactoring.guru/move-field) para mover o método e os atributos para a classe ao qual pertencem, permitindo assim uma maior coesão e um baixo acoplamento.

```java
public class ListaLigada<T> {

    private Noh<T> primeiroNoh;
    private Noh<T> ultimoNoh;
    private int tamanho;

    public ListaLigada() {
        this.primeiroNoh = null;
        this.ultimoNoh = null;
        this.tamanho = 0;
    }

    public T recuperar(int posicao) {
        Noh<T> noh = recuperarNoh(posicao);
        if (noh != null) {
            return noh.getElemento();
        }
        return null;
    }

    public int tamanho() {
        return this.tamanho;
    }

    private Noh<T> recuperarNoh(int posicao) {
        if (posicao >= tamanho() || posicao < 0) {
            throw new IllegalArgumentException(
                String.format("Posição %d inválida!", posicao)
            );
        }
        Noh<T> resultado = null;
        for (int i = 0; i <= posicao; i++) {
            if (i == 0) {
                resultado = this.primeiroNoh;
            } else {
                resultado = resultado.getProximo();
            }
        }
        return resultado;
    }

    public double total() {
        double total = 0;
        int x = 0;
        while (x < tamanho()) {
            total =
                total +
                (recuperar(x).getPreco() * recuperar(x).getQuantidade());
            x++;
        }
        return total;
    }
}

public class App {

    public static void main(String[] args) throws Exception {
        try {
            ListaLigada<Item> item = new ListaLigada<Item>();
            double total = item.total();
            System.out.println(
                "Valor total dos itens na Lista Ligada de compra 'item':" +
                total
            );
        } catch (Exception e) {
            System.out.println("Erro: " + e);
        }
    }
}
```