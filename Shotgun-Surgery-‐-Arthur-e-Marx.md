## O que é Shotgun Surgery

O code smell conhecido como Shotgun Surgery ocorre quando uma única alteração no sistema requer modificações em múltiplas classes ou métodos espalhados pelo código. Isso dificulta a manutenção e aumenta a probabilidade de erros, pois uma pequena mudança pode ter impactos em diversas partes do sistema.

```java

public class Account {
    private String type;
    private String accountNumber;
    private int amount;

    public Account(String type, String accountNumber, int amount) {
        this.amount = amount;
        this.type = type;
        this.accountNumber = accountNumber;
    }

    public void debit(int debit) throws Exception {
        if (amount <= 500) {
            throw new Exception("Minimum balance should be over 500");
        }
        amount = amount - debit;
        System.out.println("Now amount is" + amount);
    }

    public void transfer(Account from, Account to, int creditAmount) throws Exception {
        if (from.amount <= 500) {
            throw new Exception("Minimum balance should be over 500");
        }
        to.amount = to.amount + creditAmount;
    }

    public void sendWarningMessage() {
        if (amount <= 500) {
            System.out.println("Amount should be over 500");
        }
    }
}

```

Neste exemplo, a classe Account possui métodos que verificam se o saldo é superior a 500 antes de realizar operações. Essa verificação é repetida em vários métodos.

## Refatoração

Para resolver esse problema, podemos extrair a lógica de verificação para um método privado comum, evitando a repetição de código e facilitando futuras manutenções (_**Move Method**_) https://refactoring.guru/move-method.

```java

public class Account {
    private String type;
    private String accountNumber;
    private int amount;

    public Account(String type, String accountNumber, int amount) {
        this.amount = amount;
        this.type = type;
        this.accountNumber = accountNumber;
    }

    private void validateMinimumBalance() throws Exception {
        if (amount <= 500) {
            throw new Exception("Minimum balance should be over 500");
        }
    }

    public void debit(int debit) throws Exception {
        validateMinimumBalance();
        amount = amount - debit;
        System.out.println("Now amount is" + amount);
    }

    public void transfer(Account to, int creditAmount) throws Exception {
        validateMinimumBalance();
        to.amount = to.amount + creditAmount;
    }

    public void sendWarningMessage() {
        if (amount <= 500) {
            System.out.println("Amount should be over 500");
        }
    }
}

```

## Correção

Criamos o método privado validateMinimumBalance() que contém a lógica de verificação do saldo mínimo.

Nos métodos debit() e transfer(), substituímos a verificação direta pela chamada ao método validateMinimumBalance(), eliminando a duplicação de código.

Com a lógica centralizada, futuras alterações na regra de saldo mínimo podem ser feitas em um único local, reduzindo a chance de erros e facilitando a manutenção.

Referência: https://gist.github.com/jimmykurian/1732868.