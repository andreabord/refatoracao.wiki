## O que é?

Trata-se de um problema de codificação que se refere ao uso de tipos de estruturas de dados primitivas (como int, String, entre outros) para representar conceitos mais complexos ou abstratos de determinado domínio. 

## Como ocorre?

Ocorre quando usa-se tipos primitivos para representação de entidades que deveriam ser objetos complexos, como números de telefone, endereços ou identificadores, em vez de criar classes dedicadas.

## Qual é o problema?

O código que possui este tipo de code smell acaba tendo verificações e validações repetidas em vários lugares (código repetido). Isso pode levar a um código mais propenso a erros, de difícil manutenção e com baixa legibilidade.

## Exemplo:

No trecho abaixo, é utilizado um tipo primitivo String para armazenar e realizar validações desse atributo.

```java
public class Cliente {
    private String nome;
    private String cpf; 

    public Cliente(String nome, String cpf) {
        if (cpf.length() != 11 || !cpf.matches("\\d+")){
              //... demais validacoes  
            throw new IllegalArgumentException("CPF inválido");
        }
        this.nome = nome;
        this.cpf = cpf;
    }
```
## Como resolver?

Uma solução otimizada deveria realizar o encapsulamento e distribuir as responsabilidades de validação centralizadas. O produto final é um código mais limpo e legível, além de ele poderá ser estendido por outras classes sem que haja necessidade de reescrita em diversos arquivos caso necessite de alteração, conforme o exemplo a seguir:

```java
public class CPF {
    private final String valor;

    public CPF(String valor) {
        valor = valor.replaceAll("\\D", ""); // Remove qualquer caractere não numérico
        if (!isValidCPF(valor)) {
            throw new IllegalArgumentException("CPF inválido");
        }
        this.valor = valor;
    }

    private boolean isValidCPF(String cpf) {
        if (cpf == null || cpf.length() != 11 || cpf.matches("(\\d)\\1{10}")) {
            return false; // Verifica CPFs como "11111111111"
        }

        int[] pesos1 = {10, 9, 8, 7, 6, 5, 4, 3, 2};
        int[] pesos2 = {11, 10, 9, 8, 7, 6, 5, 4, 3, 2};

        int primeiroDigito = calcularDigito(cpf.substring(0, 9), pesos1);
        int segundoDigito = calcularDigito(cpf.substring(0, 9) + primeiroDigito, pesos2);

        return cpf.equals(cpf.substring(0, 9) + primeiroDigito + segundoDigito);
    }

    private int calcularDigito(String base, int[] pesos) {
        int soma = 0;
        for (int i = 0; i < base.length(); i++) {
            soma += Character.getNumericValue(base.charAt(i)) * pesos[i];
        }
        int resto = soma % 11;
        return (resto < 2) ? 0 : 11 - resto;
    }

    @Override
    public String toString() {
        return valor;
    }

    public static void main(String[] args) {
        try {
            CPF cpf = new CPF("12345678909"); // Insira um CPF de teste
            System.out.println("CPF válido: " + cpf);
        } catch (IllegalArgumentException e) {
            System.out.println(e.getMessage());
        }
    }
}
```


