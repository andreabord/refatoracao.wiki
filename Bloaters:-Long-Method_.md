## Long Method: O quê é?
O tipo Long Method é um trecho de código que possui métodos que desempenham mais de uma função, são códigos que por fazerem muitas coisas são muito extensos, dificultando a manutenção, flexibilidade e legibilidade.


## Como / Quando Ocorre?
Quando utilizamos muitas operações fora do escopo do objetivo da assinatura de uma função, isto é, um código que faz várias e diferentes operações, também ocorre quando o método utiliza uma ou mais variáveis locais (temporárias). 


## Como Resolver?
Podemos resolver apenas dividindo aquele método em sub métodos, em que, cada um terá uma função específica que antes eram desempenhadas por aquele método.  Utilizando o padrão **[Replace temp With Query](https://refactoring.guru/replace-temp-with-query)** (Substituir uma Variável Temporária por um Método) e **[Replace Method With Metod Object](https://refactoring.guru/replace-method-with-method-object)** (Substituir métodos por por “objetos”).

Padrão Replace Temporary With Query; encapsulamos uma variável local em um método, por exemplo:

```java
Public Double CalculatePriceAfterDiscount(int quantity, int itemPrice){
    Double orderValue = quantity * itemPrice;
    if(orderValue > 250) {
        return orderValue * 0.95;
    }
    else {
        return orderValue;
    }       
}
```
Neste código temos a variável temporária“orderValue”, que guarda o valor total de uma transação, dentro de um método que verifica se o valor da transação é passível de desconto ou não

Neste caso é desejável utilizar o padrão Replace Temporary With Query;

```java
public Double CalculatePriceAfterDiscount(int quantity, int itemPrice){
    if(getOrderValue(quantity, itemPrice) > 250) {
        return getOrderValue(quantity, itemPrice) * 0.95;
    }
    else {
        return getOrderValue(quantity, itemPrice);
    }       
}
```
Nesse novo código temos um método apenas para obter o valor da ordem de compra, aplicando o encapsulamento.

Alternativamente podemos utilizar o padrão Replace Method with Method Object, A ideia é extrair a lógica de um método muito longo para um objeto separado, tornando o código mais modular e legível. 

Veja a seguinte classe e seu método, criado para fazer um cálculo de imposto de renda
```java
Public Class pessoa {
    private Double salarioBruto;
    private Double dependentes;

    public Double calcularImpostoDeRenda() {
        Double baseCalculo = salarioBruto - (dependentes * 189.59);
        Double aliquota = 0.275;
        Double deducao = 8613.64;
        Double imposto = (baseCalculo * aliquota) - deducao;
        if (imposto < 0 ) {
            imposto = 0;
        }
        return imposto;
    }
}
```
O método CalcularImpostoDeRenda() é longo, o que dificulta a flexibilidade e legibilidade do código.
aplicando o padrão Replace Method with Method Object:

```java
Public Class pessoa {
    private Double salarioBruto;
    private Double dependentes;
    
    public Double calcularImpostoRenda() {
        CalculoImpostoDeRenda calculo = new CalculoImpostoDeRenda(salarioBruto, dependentes);
        return caculo.calcular();
    }
}

Public class CalculoImpostoDeRenda{
    private Double salarioBruto;
    private Double dependentes;
    Private Double aliquota;
    Private Double deducao;

    public CalculoImpostoDeRenda(Double salarioBruto, Double dependentes) {
        this.salarioBruto = salarioBruto;
        this.dependentes = dependentes;
    }
    
    public Double getBaseCalculo () {
        return this.salarioBruto - (this.dependentes * 189.59);   
    }
    
    Public Double calcularImposto(){
        Double imposto = (getBaseCalculo() * getAliquota()) - getDeducao();
    }
    //Restante do codigo
}
```
Neste novo código, a lógica do cálculo é encapsulada dentro da classe CalculoImpostoDeRenda que é chamada na classe pessoa. 

Separando a lógica facilita a manutenção do código tornado a mais flexível e a reutilização do código, visto que a classe de calculo do imposto de renda pode ser utilizada em outros contextos.

