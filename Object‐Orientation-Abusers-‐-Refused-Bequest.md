## Refused Bequest - O que é?
O tipo Refused Bequest acontece quando, em um domínio de herança, uma determinada subclasse herda métodos que não são utilizados por ele, o termo Bequest denota que uma pessoa pode transferir seus pertences por meio de um testamento para outra pessoa, uma herdeira, porém essa pessoa pode rejeitar (Refuse) aquele testamento então, Refused Bequest (Legado Rejeitado) diz respeito a uma herança que não é utilizada.

## O problema
Nesse tipo de code smell, Uma classe herdeira de uma superclasse, que implementa os métodos da superclasse, acaba não utilizando um ou mais métodos, fazendo que aquele trecho de código seja um Código Morto (Dead Code)

## Solução
Podemos tratar esse problemas de duas formas. 

Na primeira forma; se a herança for apropriada, extraia todos os campos e métodos necessários à subclasse da classe pai e coloque-os em uma nova superclasse e defina ambas as classes para herdarem dela 

Veja o seguinte trecho de código:
```java
public class Animal{
   public void Eat(){
       System.out.println(Eating...);
   }

   public void Sleep(){
       System.out.println(Sleeping...);
   }
}

public class Bird extends Animal{
   Public void Fly(){
       System.out.println(Flying...);
   }
}


public class Penguin extends Bird{
   Public void swim(){
       System.out.println(swimming...);
   }
}
```
Perceba que a classe animal tem as funções Comer e Dormir, pássaro herda a classe animal, o que não está errado, pois pássaros comem e dormem, e a classe implementa uma nova funcionalidade que é voar. A classe pinguim herda a classe pássaro, porém pinguins não voam, então por mais que pinguim seja um pássaro há uma inconsistência no código. Nessa situação podemos fazer o seguinte:

```java
public class Penguin extends Animal{
   Public void swim(){
       System.out.println(swimming...);
   }
}
```

```java

```