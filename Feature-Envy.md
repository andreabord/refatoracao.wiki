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
        return `${this.informacaoContato.nomeRue} ${this.informacaoContato.cidade} 
        ${this.informacaoContato.estado}`
    }
}

```
