## Jessé e Norton

## O que é?

É um problema em que você tem que modificar muitos métodos de uma classe que não fazem parte da função principal da classe.

## Como ocorre?

Ocorre frequentemente devido a um código “pobre” ou que possui uma estrutura ruim ou devido a programação de copiar e colar.

## Qual o problema?

Prejudica a legibilidade do código e dificulta também a manutenção do mesmo, além de deixar o código mais propenso a erros.

## Exemplo:

Neste exemplo a classe "Funcionario" está sendo usada para imprimir o Relatório Salário e o Relatório Ferias, funções que não fazem parte da função principal da classe.

```java
public class Funcionario {

    private String nome;
    private double salarioBase;
    private int diasTrabalhados;

    public Funcionario(String nome, double salarioBase, int diasTrabalhados) {
        this.nome = nome;
        this.salarioBase = salarioBase;
        this.diasTrabalhados = diasTrabalhados;
    }

    // Método responsável por calcular o salário
    public double calcularSalario() {
        return salarioBase * 1.2; // Inclui um bônus de 20%
    }

    public int calcularFerias() {
        return diasTrabalhados / 12;
    }

    // Método responsável por imprimir um relatório simples de salário
    public void imprimirRelatorioSalario() {
        System.out.println(
            "Relatório de Salário de " + nome + ": " + calcularSalario()
        );
    }

    // Novo requisito: agora precisamos imprimir um relatório de férias
    public void imprimirRelatorioFerias() {
        System.out.println(
            "Relatório de Férias de " +
            getNome() +
            ": " +
            calcularFerias() +
            " dias"
        );
    }
}
```

## Solução

Após a refatoração, separamos o comportamento divergente da classe usando o método **"Extract Class"**, [https://refactoring.guru/extract-class](https://refactoring.guru/extract-class), assim criamos uma interface chamada "Relatorio" para ser o modelo para as duas classes que criamos para imprimir os relatórios, a classe "RelatorioSalario" e "RelatorioFerias".

```java
public class Funcionario {

    private String nome;
    private double salarioBase;
    private int diasTrabalhados;

    public Funcionario(String nome, double salarioBase, int diasTrabalhados) {
        this.nome = nome;
        this.salarioBase = salarioBase;
        this.diasTrabalhados = diasTrabalhados;
    }

    // Método responsável por calcular o salário
    public double calcularSalario() {
        return salarioBase * 1.2; // Inclui um bônus de 20%
    }

    public int calcularFerias() {
        return diasTrabalhados / 12;
    }
}

public interface Relatorio {
    void imprimir();
}

public class RelatorioSalario implements Relatorio {

    private Funcionario funcionario;

    public RelatorioSalario(Funcionario funcionario) {
        this.funcionario = funcionario;
    }

    @Override
    public void imprimir() {
        System.out.println(
            "Relatório de Salário de " +
            funcionario.getNome() +
            ": " +
            funcionario.calcularSalario()
        );
    }
}

public class RelatorioFerias implements Relatorio {

    private Funcionario funcionario;

    public RelatorioFerias(Funcionario funcionario) {
        this.funcionario = funcionario;
    }

    @Override
    public void imprimir() {
        System.out.println(
            "Relatório de Férias de " +
            funcionario.getNome() +
            ": " +
            funcionario.calcularFerias() +
            " dias"
        );
    }
}

public class Main {

    public static void main(String[] args) {
        Funcionario funcionario = new Funcionario("João", 3500.0, 300);

        Relatorio relatorioSalario = new RelatorioSalario(funcionario);
        relatorioSalario.imprimir();

        Relatorio relatorioFerias = new RelatorioFerias(funcionario);
        relatorioFerias.imprimir();
    }
}
```