# Long Method: O quê é?
O tipo Long Method é um trecho de código que possui métodos que desempenham mais de uma função, ou códigos que utilizam variáveis temporárias nos métodos, normalmente possuem muitas linhas de código, dificultando a manutenção, flexibilidade e legibilidade.

# Como Resolver?
Podemos resolver apenas dividindo aquele método em sub métodos, em que, cada um terá uma função específica que antes eram desempenhadas por aquele método.  Utilizando o padrão Replace Temporary With Query (Substituir uma Variável Temporária por um Método) e Replace Method with Method Object (Substituir métodos por por “objetos”).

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



