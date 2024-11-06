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

Uma solução otimizada deveria realizar o encapsulamento e distribuir as responsabilidades de validação centralizadas. O produto final é um código mais limpo e legível, além de ele poderá ser estendido por outras classes sem que haja necessidade de reescrita em diversos arquivos caso necessite de alteração. O exemplo a seguir emprega uma das soluções listadas no livro Refactoring de Martin Fowler, denominda "Replace Data Value with Object".

```java
public class CPF {
    private final String valor;

    public CPF(String valor) {
        valor = valor.replaceAll("\\D", ""); 
        if (!validaCPF(valor)) {
            throw new IllegalArgumentException("CPF inválido");
        }
        this.valor = valor;
    }

    private boolean validaCPF(String cpf) {
        if (cpf == null || cpf.length() != 11 || cpf.matches("(\\d)\\1{10}")) 
              //... demais validacoes     
        {
            return false; 
        }

    @Override
    public String toString() {
        return valor;
    }

```
## Referências:
FOWLER, Martin. **Refactoring:** improving the desing of existing code. 2. ed. Estados Unidos da América: Pearson Education, 2019.

PRIMITIVE OBSESSION. Disponível em: https://refactoring.guru/smells/primitive-obsession. Acesso em: 05 nov. 2024.

