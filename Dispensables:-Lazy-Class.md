## O que é?

É um problema em que uma classe não está desempenhando um papel relevante e é dispensável.

## Como ocorre?

Pode ocorrer quando uma classe está muito pequena após algum tipo de refatoração, não possui um papel que faça diferença no código ou foi criada para suportar desenvolvimento futuro que nunca aconteceu.

## Qual o problema?

Deixa o código mais extenso que o necessário e dificulta a manutenção.

## Exemplo:

Neste exemplo a classe "ItemABC" herda a classe "Item", no entanto a classe Item não desempenha nenhum papel relevante ou que "faça diferença" no código porque a classe "Item" possui basicamente apenas os atributos "nome", "preco" e "quantidade" e os métodos para retornar estes atributos, que são herdados apenas pela classe "ItemABC".

```java
public class Item {

    private String nome;
    private double preco;
    private int quantidade;

    public Item(String nome, double preco, int quantidade) {
        this.nome = nome;
        this.preco = preco;
        this.quantidade = quantidade;
    }

    public String getNome() {
        return nome;
    }

    public double getPreco() {
        return preco;
    }

    public int getQuantidade() {
        return quantidade;
    }

    public String toString() {
        return (
            "Item: " +
            this.nome +
            " | Preço: " +
            this.preco +
            " | Quantidade: " +
            this.quantidade
        );
    }
}

public class ItemABC extends Item {

    private double valorTotal;
    private double totalAcumulado;
    private double percent;
    private double percentAcumulada;
    private char classe;

    public ItemABC(
        String nome,
        double preco,
        int quantidade,
        double valorTotal,
        double totalAcumulado,
        double percent,
        double percentAcumulada,
        char classe
    ) {
        super(nome, preco, quantidade);
        this.valorTotal = valorTotal;
        this.totalAcumulado = totalAcumulado;
        this.percent = percent;
        this.percentAcumulada = percentAcumulada;
        this.classe = classe;
    }

    @Override
    public String toString() {
        return (
            "Item: " +
            super.getNome() +
            " | Preço: " +
            String.format("%.3f", super.getPreco()) +
            " | Quantidade: " +
            super.getQuantidade() +
            " | Valor Item: " +
            String.format("%.3f", this.valorTotal) +
            " | Total Acumulado: " +
            String.format("%.3f", this.totalAcumulado) +
            " | % do Total: " +
            String.format("%.3f", this.percent) +
            " | % Acumulada: " +
            String.format("%.3f", this.percentAcumulada) +
            " | Classe: " +
            this.classe
        );
    }
}
```

## Solução

Após refatoração, em que usamos o método [Collapse Hierarchy](https://refactoring.guru/collapse-hierarchy) para passar os atributos "nome", "preco" e "quantidade" e os métodos para retornar estes atributos da classe "Item" para a classe "ItemABC" juntando a superclasse com a subclasse na classe "ItemABC".
**Observação**: esta estatégia é valida porque há apenas uma subclasse da classe "Item", o que torna a classe "Item", neste caso, irrelevante, e que não aconteceria caso no futuro, por exemplo, houver outras subclasses da classe "Item".

```java
public class ItemABC {

    private String nome;
    private double preco;
    private int quantidade;
    private double valorTotal;
    private double totalAcumulado;
    private double percent;
    private double percentAcumulada;
    private char classe;

    public ItemABC(
        String nome,
        double preco,
        int quantidade,
        double valorTotal,
        double totalAcumulado,
        double percent,
        double percentAcumulada,
        char classe
    ) {
        this.nome = nome;
        this.preco = preco;
        this.quantidade = quantidade;
        this.valorTotal = valorTotal;
        this.totalAcumulado = totalAcumulado;
        this.percent = percent;
        this.percentAcumulada = percentAcumulada;
        this.classe = classe;
    }

    public String getNome() {
        return nome;
    }

    public double getPreco() {
        return preco;
    }

    public int getQuantidade() {
        return quantidade;
    }

    @Override
    public String toString() {
        return (
            "Item: " +
            getNome() +
            " | Preço: " +
            String.format("%.3f", getPreco()) +
            " | Quantidade: " +
            getQuantidade() +
            " | Valor Item: " +
            String.format("%.3f", this.valorTotal) +
            " | Total Acumulado: " +
            String.format("%.3f", this.totalAcumulado) +
            " | % do Total: " +
            String.format("%.3f", this.percent) +
            " | % Acumulada: " +
            String.format("%.3f", this.percentAcumulada) +
            " | Classe: " +
            this.classe
        );
    }
}
```