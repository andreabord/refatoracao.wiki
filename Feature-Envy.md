## O que é?
Couplers são aqueles códigos que contribuem para um acoplamento excessivo entre classes e métodos.

## Como ocorre?
Featury Envy acontece quando uma classe A utiliza recursos de uma classe B mais do que a própria classe B. Acontece quando os campos de uma determinada classe são utilizados e movidos para outra classe.

Exemplo de codigo:
No exemplo seguinte, temos um codigo para recuperar dados de um cliente:

```java
public class informacaoContato{
    public String nomeRua;
    public String cidade;
    public String estado;


    public informacaoContato(String nomeRua, String cidade, String estado){
        this.nomeRua = nomeRua;
        this.cidade = cidade;
        this.estado = estado;
    }
}

class Cliente{
    //Atributos e recursos... 
   
    public Cliente(String nomeCliente, String nomeRua, String cidade, String estado){
        this.nomeCliente = nomeCliente;
        this.informacaoContato = new informacaoContato(nomeRua, cidade, estado);
    }

    public String getInformacaoContatoCliente(){
        return this.nomeRua + ", " + this.cidade + " - " + this.estado;
    }
}

```
Nesse caso, a classe cliente que utiliza os métodos de informacaoContato, além de isso diminuir a flexibilidade do código os atributos são públicos a classe cliente o que não é desejável

## Solução
Para lidar com esse tipo de code smell podemos mover o os atributos utilizado na classe cliente em um método dentro da classe informacaoContato
[ Move Method](https://refactoring.guru/move-method)

Código Refatorado
```java
public class informacaoContato{
    public String nomeRua;
    public String cidade;
    public String estado;


    public informacaoContato(String nomeRua, String cidade, String estado){
        this.nomeRua = nomeRua;
        this.cidade = cidade;
        this.estado = estado;
    }

    public string getInformacaoContato(){
        return this.nomeRua + ", " + this.cidade + " - " + this.estado;   
    }
}

class Cliente{
    //Atributos e recursos... 
   
    public Cliente(String nomeCliente, String nomeRua, String cidade, String estado){
        this.nomeCliente = nomeCliente;
        this.informacaoContato = new informacaoContato(nomeRua, cidade, estado);
    }

    public String getInformacaoContatoCliente(){
        return this.informacaoContato.getInformacaoContato();
    }
}

```
Outras soluções
Quando apenas uma parte do codigo acessa os atributos de outra classe, ou caso um método chame funções de muitas classes, analise qual classe contém a maior parte dos dados chamados pelo metodo e mova apenas essa parte em questão com [Extract Method](https://refactoring.guru/extract-method)


### Referências Bibliográficas; 

GURU, Refactoring. Code Smells: refactoring. refactoring. 2024. Disponível em: https://refactoring.guru/pt-br/refactoring/smells. Acesso em: 12 nov. 2024.

MAZE, Code et al. Refactoring Object-Orientation Abusers in C#. 2023. Disponível em: https://code-maze.com/csharp-refactoring-object-orientation-abusers/. Acesso em: 12 nov. 2024.

COODESH, Especialista. O que é Code Smell? 2024. Disponível em: https://coodesh.com/blog/dicionario/o-que-e-code-smell/#:~:text=Object-Orientation%20Abusers,muitos%20ifs%20ou%20switches%20complexos. Acesso em: 12 nov. 2024.

LEIVA, Jesús Mejías. Code Smell: shotgun surgery. Shotgun Surgery. 2023. Originalmente publicado no blog.susomejias.dev. Disponível em: https://dev.to/producthackers/code-smell-shotgun-surgery-2k30. Acesso em: 12 nov. 2024.

S, Pavan Kumar. Refactoring: code smells-couplers. Code Smells-Couplers. 2022. Publicado em TestVagrant. Disponível em: https://medium.com/testvagrant/refactoring-code-smells-couplers-d85d725a4d8f. Acesso em: 12 nov. 2024

### Códigos tirados de;

Code maze em code-maze.com
(https://code-maze.com/csharp-refactoring-bloated-code/
 https://github.com/andreabord/refatoracao/wiki/Object%E2%80%90Orientation-Abusers-%E2%80%90-Refused-Bequest)

Medium em medium.com
(https://medium.com/testvagrant/refactoring-code-smells-couplers-d85d725a4d8f)

Dev em DEV.to
(https://dev.to/producthackers/code-smell-shotgun-surgery-2k30)