## O que é?
Change Preventers, ou Preventores de alteração, acontecem quando, em um desenvolvimento de software, caso você precise alterar um código de alguma classe / método essa alteração precisará ser feita em outras partes do código

## Como ocorre?
Shotgun Surgery acontece quando há pequenas alterações em diversas partes do código / programa, o problema ocorre quando uma única responsabilidade foi dividida entre um grande número de classes

Exemplo de codigo:
No código abaixo, temos uma aplicação bancária com métodos de transferência de valores entre contas, imagine que nesse banco as transferências possuem um balanço mínimo para poder ocorrerem

```java
public class Account {
    private double amount;
 
    public Account(double amount) { 
        this.amount = amount; // ... 
    }

    public void debit(double debitAmount) { 
        if (this.amount <= 1000) { 
        throw new IllegalArgumentException("Minimum balance should be over 1000"); 
        } // ... 
    } 

    public void transfer(Account from, Account to, double transferAmount) { 
        if (from.amount <= 1000) { 
        throw new IllegalArgumentException("Minimum balance should be over 1000"); 
        } // ... 
    } 
}
```
Nesse caso, se o balanço mínimo for alterado, ambos os métodos precisariam ser alterados manualmente, o que dificulta a manutenção e favorece a chance de ocorrer bugs e erros.

## Solução

Para solucionarmos esse problema podemos encapsular o processo em um método, em casos mais extremo no qual uma classe inteira precisa ser mudada, delega-se aquela função ou método em uma classe nova - [Move Method](https://refactoring.guru/move-method) -- [Move Field](https://refactoring.guru/move-field)

Se mover o código para a mesma classe deixa as classes originais quase vazias, tente se livrar dessas classes por meio de [Inline Class](https://refactoring.guru/inline-class)
```java
public class Account { 
    private double amount; 

    public Account(double amount) { 
        this.amount = amount; 
    } 

    private void assertMinimumBalance(double amount) { 
        final double MINIMUM_AMOUNT = 1000; 
        if (amount <= MINIMUM_AMOUNT) { 
            throw new IllegalArgumentException("Minimum balance should be over " + MINIMUM_AMOUNT); 
        } 
    } 

    public void debit(double debitAmount) { 
        assertMinimumBalance(this.amount - debitAmount); 
        this.amount -= debitAmount; 
    } 

    public void transfer(Account from, Account to, double transferAmount) { 			
        from.assertMinimumBalance(from.amount - transferAmount);  
        from.amount -= transferAmount; to.amount += transferAmount; 
    } 
}

```
Agora o código está encapsulado em um novo método criado para isso, caso haja alguma mudança, apenas o método que calcula a lógica do balanço será alterado