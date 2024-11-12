## Refused Bequest - O que é?
O tipo Refused Bequest acontece quando, em um domínio de herança, uma determinada subclasse herda métodos que não são utilizados por ele, o termo Bequest denota que uma pessoa pode transferir seus pertences por meio de um testamento para outra pessoa, uma herdeira, porém essa pessoa pode rejeitar (Refuse) aquele testamento então, Refused Bequest (Legado Rejeitado) diz respeito a uma herança que não é utilizada.

## O problema
Nesse tipo de code smell, Uma classe herdeira de uma superclasse, que implementa os métodos da superclasse, acaba não utilizando um ou mais métodos, fazendo que aquele trecho de código seja um Código Morto (Dead Code)

## Solução
Podemos tratar esse problemas de duas formas. 

### Priemeira Forma

Na primeira forma; se a herança for apropriada, extraia todos os campos e métodos necessários à subclasse da classe pai e coloque-os em uma nova superclasse e defina ambas as classes para herdarem dela - [Extract Superclass](https://refactoring.guru/extract-superclass)

Veja o seguinte trecho de código:
```java
public class Animal{
   public void Comer(){
       System.out.println(Comer...);
   }

   public void Dormir(){
       System.out.println(Dormindo...);
   }
}

public class Bird extends Animal{
   Public void Voar(){
       System.out.println(Voando...);
   }
}


public class Penguin extends Bird{
   Public void nadar(){
       System.out.println(Nadando...);
   }
}
```
Perceba que a classe animal tem as funções Comer e Dormir, pássaro herda a classe animal, o que não está errado, pois pássaros comem e dormem, e a classe implementa uma nova funcionalidade que é voar. A classe pinguim herda a classe pássaro, porém pinguins não voam, então por mais que pinguim seja um pássaro há uma inconsistência no código. Nessa situação podemos fazer o seguinte:

```java
public class Penguin extends Animal{
   public void nadar(){
       System.out.println(Nadando...);
   }
}
```
Agora, pinguim herda todas a características de animal e não de pássaro, assim o método voar não será mais um “Dead code” dentro da classe pinguim

### Segunda Forma

No segundo exemplo, veja o seguinte trecho de código que representa um contracheque, ou seja, um documento que detalha o pagamento de um funcionário por um determinado período

```java
public class Pagamento{
   private double taxaHora;
   private double horasTrabalhadas;
   private double taxaHoraExtra;

   public Pagamento(double taxaHora, double horasTrabalhadas, double taxaHorasExtra){
      this.taxaHora = taxaHora;
      this.horasTrabalhadas = horasTrabalhadas;
      this.taxaHorasExtra = 1.5 * taxaHora;
   }

   public double calculaPagamento(){
       return this.taxaHora * horasTrabalhadas;  
   }

   public double getTaxaHoraExtra(){
       return this.taxaHoraExtra;
   }
}
```

Agora temos a classe empregado que Herda de Paycheck:

```java
public class Empregado extends Pagamento{
    private String Nome;
    private String Cargo;
    //Diversos outros atributos relevantes ao empregado

    public Empregado(double taxaHora, double horasTrabalhadas){
        super(double taxaHora, double horasTrabalhadas);
    }

    // Gets e Sets...
}
```
É fácil obter o valor do pagamento do funcionário chamando o método “CalculatePay()”  no objeto “Employee”porém, essa lógia não é ideal, pois temos um relacionamento “É-um” entre pagamento e empregado, o quê, semanticamente é incorreto pois um funcionário não é um contra-cheque ou um tipo de contra-cheque e, ao herdar Paycheck, detalhes de como o pagamento é calculado (taxa horária, horas trabalhadas e hora extra) se tornam públicos para a classe empregado, o que pode não ser desejável. 

Nesse caso utilizar o padrão “Substituir a herança por delegação” faz sentido.
[Replace Inheritence With Delegation](https://refactoring.guru/replace-inheritance-with-delegation)

```java
public class Empregado{
    private String Nome;
    private String Cargo;
    private Pagamento pagamento.
    //Diversos outros atributos relevantes ao empregado

    public Empregado(Pagamento pagamento){
        this.pagamento = pagamento;
    }

    public class Pagamento(){
        return pagamento.CalculaPagamento();
    }
    // Gets e Sets...
}
```
Perceba que agora a herança deixa de existir e delegamos a função para um objeto do tipo paycheck que é usado dentro da classe funcionário

