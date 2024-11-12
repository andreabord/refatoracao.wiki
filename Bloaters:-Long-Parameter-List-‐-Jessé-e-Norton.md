## O que é?

É um problema em que uma grande quantidade de parâmetros/dados são usados em um ou mais métodos, o que dificulta o entendimento.

## Como ocorre?

É um problema em que são passados muitos parâmetros para um método. Em vez disso é recomendado usar informações do próprio objeto e caso não seja suficiente pode-se usar outro objeto para se passar o restante dos parâmetros.

## Qual o problema?

Prejudica a legibilidade do código e dificulta a manutenção.

## Exemplo:

Aqui temos um exemplo em que são passados os parâmetros "data de inicio", "data de fim" e "salario" para a função "retorna_ferias()" de um objeto da Classe "Funcionario". No entanto, caso trabalharmos com grande volume de dados, passar esses parametros para cada metodo de cada objeto torna-se algo mais difício de se fazer e dificulta também o entendimento.

```java
public class Empresa {

    private String nome;
    private List<Funcionario> funcionario = new List<Funcionario>();

    public Empresa(
        String nome
    ) {
        this.nome = nome;
    }

    public void addFuncionario(Funcionario funcionario){
        this.funcionario.add(funcionario);
    }

    public void delFuncionario(Funcionario funcionario){
        this.funcionario.remove(funcionario);
    }

    public Funcionario getFuncionario(int index){
        return this.funcionario.get(index);
    }


}

public class Funcionario {

    private String nome_funcionario;


    public Funcionario(
        String nome_funcionario, double salario
    ) {
        this.nome_funcionario = nome_funcionario;
        this.salario = salario;
    }



    public String retorna_ferias(String data_ini, String  data_fim, double salario) {
        DateTimeFormatter dtf = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        LocalDateTime data1 = LocalDate.parse(data_ini, dtf);
        LocalDateTime data2 = LocalDate.parse(data_fim, dtf);
        long diasPercorridos = Duration.between(date1, date2).toDays();
        long diasFerias = diasPercorridos / 12;
        return (
            "O funcionario " +
            this.nome_funcionario +
            " tem direito a " +
            diasFerias +
            " dias de ferias remuneradas, totalizando R$" + (diasFerias/30)* salario;
        );
    }
}

public class Main {

    public static void main(String[] args) {
        Empresa empresa = new Empresa("Agrolandia S.A.");

        Funcionario Joao = new Funcionario("Joao");


        empresa.addFuncionario(Joao);

        System.out.println(empresa.getFuncionario(0).retorna_ferias("12/11/2014","12/12/2015", 1500));
    }
}
```

## Solução

Assim, para refatoração usamos os métodos "**Preserve Whole Object**", [https://refactoring.guru/preserve-whole-object](https://refactoring.guru/preserve-whole-object), em que preservamos o objeto "Funcionario" inteiro, em vez de passar o salario separado, por exemplo, e "**Introduce Parameter Object**",[https://refactoring.guru/introduce-parameter-object](https://refactoring.guru/introduce-parameter-object), em que podemos reutilizar a data já definida em um objeto, por exemplo, para ser usada em métodos de outros objetos que irão utilizar estes mesmos parâmetros.

```java
public class Data{
    private String dataInicio;
    private String dataFim;

    public Data(String dataInicio, String dataFim){
        this.dataInicio = dataInicio;
        this.dataFim = dataFim;
    }

	public String getDataInicio() {
		return dataInicio;
	}

	public String getDataFim() {
		return dataFim;
	}
}

public class Empresa {

    private String nome;
    private List<Funcionario> funcionario = new List<Funcionario>();

    public Empresa(
        String nome
    ) {
        this.nome = nome;
    }

    public void addFuncionario(Funcionario funcionario){
        this.funcionario.add(funcionario);
    }

    public void delFuncionario(Funcionario funcionario){
        this.funcionario.remove(funcionario);
    }

    public Funcionario getFuncionario(int index){
        return this.funcionario.get(index);
    }

}

public class Funcionario {

    private String nome_funcionario;
    private double salario;

    public Funcionario(
        String nome_funcionario, double salario
    ) {
        this.nome_funcionario = nome_funcionario;
        this.salario = salario;
    }

    public String retorna_ferias(Data data) {
        DateTimeFormatter dtf = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        LocalDateTime data1 = LocalDate.parse(data.getDataInicio(), dtf);
        LocalDateTime data2 = LocalDate.parse(data.getDataFim(), dtf);
        long diasPercorridos = Duration.between(date1, date2).toDays();
        long diasFerias = diasPercorridos / 12;
        return (
            "O funcionario " +
            this.nome_funcionario +
            " tem direito a " +
            diasFerias +
            " dias de ferias remuneradas, totalizando R$" + (diasFerias/30)* this.salario;
        );
    }
}



public class Main {

    public static void main(String[] args) {
        Empresa empresa = new Empresa("Agrolandia S.A.");

        Funcionario Joao = new Funcionario("Joao", 1500);
        Funcionario Maria = new Funcionario("Maria", 1250);

        Data data = new Data("12/11/2014","12/12/2015");

        empresa.addFuncionario(Joao);
        empresa.addFuncionario(Maria);

        System.out.println(empresa.getFuncionario(0).retorna_ferias(data));
        System.out.println(empresa.getFuncionario(1).retorna_ferias(data));
    }
}
```