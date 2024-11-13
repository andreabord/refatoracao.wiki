## O que é? 
Dispensables, ou dispensáveis são códigos não há um uso para ele, são desnecessários, no momento atual.

O tipo Speculative Gererality diz respeito há códigos que foram desenvolvidos pensando na implementação futura deles, diferente de dead codes que estavam sendo utilizados mas devido a mudanças se tornaram inutilizados. Enquanto isso pode ser considerado uma boa prática visando manter o programa com uma manutenção fácil e adequada o excesso desse tipo de código trás complexidade excessiva e diminui a facilidade de manutenção e legibilidade.

## Como ocorre?

Esse problema ocorre quando códigos, classes, interfaces e abstrações não são utilizadas no momento atual pelo programa, ou também, quando o código possui uma complexidade desnecessária para resolver problemas que poderiam ser resolvidos de forma mais “fácil”.

## Solução
Para se livrar desse tipo de code smell, é necessário avaliar a necessidade daquela implementação, dependendo da necessidade remova-o ou simplifique-a. Utilizar boas práticas recomendadas também é um jeito de prevenir que seu código contenha esse code smell. Para lidar com hierarquias de classes podemos utilizar os padrões Colapsar hierarquia [Collapse Hierarchy](https://refactoring.guru/collapse-hierarchy) ou Classe embutida [Inline Class](https://refactoring.guru/inline-class) ja para lidar com métodos e atributos podemos utilizar o Método Embutido [Inline Method](https://refactoring.guru/inline-method) e a remoção de parâmetros [Remove Parameter](https://refactoring.guru/remove-parameter)



Utilizar o padrão YAGNI (You Aren’t Gonna Need It); implementar apenas o que é necessário agora, pode ser desejável visando o “bem estar” do código.

Exemplo de código:

No código a seguir, temos um exemplo de código de um e-commerce que lida apenas com produtos físicos, a classe produtoDigital, está ali como uma prevenção para o futuro, imaginando que a loja comece a vender produtos digitais no futuro. A complexidade do código é desnecessária para o momento atual, o que trará mais manutenção e custo para a empresa manter esse e-commerce

```java
public abstract class Produto { 
    private String nome; 
    private double preco; 

    public abstract double calcularFrete(); 
} 

public class ProdutoFisico extends Produto { 
    private double peso; 
    private double altura; 
    private double largura; 
    private double comprimento; 

    @Override public double calcularFrete() { 
    // Lógica para calcular o frete de um produto físico // ... 
    } 
} 

public class ProdutoDigital extends Produto { 
    private long tamanhoArquivo; 
    private String formato; 

    //Restante do código
}

```
Código refatorado com **"Collapse Hieraychy"**

```java
public abstract class Produto { 
    private String nome; 
    private double preco; 
    private double peso; 
    private double altura; 
    private double largura; 
    private double comprimento;

    public double calcularFrete(double preco){
        //Lógica para calcular o frete do produto	
    }; 

//Getters e Setters
}

```