## Refused Bequest - O que é?
O tipo Refused Bequest acontece quando, em um domínio de herança, uma determinada subclasse herda métodos que não são utilizados por ele, o termo Bequest denota que uma pessoa pode transferir seus pertences por meio de um testamento para outra pessoa, uma herdeira, porém essa pessoa pode rejeitar (Refuse) aquele testamento então, Refused Bequest (Legado Rejeitado) diz respeito a uma herança que não é utilizada.

## O problema
Nesse tipo de code smell, Uma classe herdeira de uma superclasse, que implementa os métodos da superclasse, acaba não utilizando um ou mais métodos, fazendo que aquele trecho de código seja um Código Morto (Dead Code)

## Solução
Podemos tratar esse problemas de duas formas. 

Na primeira forma; se a herança for apropriada, extraia todos os campos e métodos necessários à subclasse da classe pai e coloque-os em uma nova superclasse e defina ambas as classes para herdarem dela 

Veja o seguinte trecho de código:
```java
Public Class Animal{
   Public void Eat(){
       System.out.println(Eating...);
   }

   Public void Sleep(){
       System.out.println(Sleeping...);
   }
}

Public Class Bird extends Animal{
   Public void Fly(){
       System.out.println(Flying...);
   }
}
```