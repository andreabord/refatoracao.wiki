## O que é?
Message Chains é um trecho de código que faz várias chamadas encadeadas de métodos ou propriedades de diferentes objetos, esse padrão pode se parecer com objA.getB().getC().getD(). Embora sejam pequenas cadeias, esse acoplamento em sequência gera problemas significativos à medida que o código cresce em complexidade.

## Como ocorre?
Ocorre quando uma classe depende de métodos ou propriedades de uma série de outras classes, formando uma corrente de chamadas. Por exemplo, um método pode começar a acessar dados de um objeto, que acessa outro objeto, e assim por diante.

## Qual é o problema?
Message Chains representam um alto nível de acoplamento entre classes, isso significa que a classe inicial está diretamente conectada às classes intermediárias, expondo detalhes internos, isso viola o princípio de encapsulamento e dificulta a manutenção, pois qualquer mudança em uma das classes intermediárias pode afetar outras partes do código.

## Exemplo message chains:
Um objeto está chamando métodos de forma encadeada em outros objetos
* customer é o objeto principal do qual estamos partindo.
* getOrder() retorna um objeto Order.
* getDelivery() retorna um objeto Delivery.
* getAddress() retorna um objeto Address.
* getCity() retorna o nome da cidade como String.
Nesse caso para que customer possa acessar city, ele precisa saber que existem os métodos getOrder(), getDelivery(), getAddress(), e getCity(), o que cria uma forte dependência entre esses objetos.

```java
String city = customer.getOrder().getDelivery().getAddress().getCity();
```

## Refatoração:
[Hide Delegate](https://refactoring.guru/hide-delegate) é uma forma de abordagem para resolver problemas de Message Chains, essa técnica faz com que o objeto principal oculte as chamadas de métodos de outros objetos, delegando essas chamadas internamente.
A refatoração irá reduzir o acoplamento, facilitar mudanças, ou seja, se a estrutura de Order, Delivery ou Address mudar, apenas o método getCityFromOrder() precisa ser atualizado.

```java
public class Customer {
    private Order order;

    public String getCityFromOrder() {
        if (order != null && order.getDelivery() != null && order.getDelivery().getAddress() != null) {
            return order.getDelivery().getAddress().getCity();
        }
        return null; 
    }
}

String city = customer.getCityFromOrder();
```
