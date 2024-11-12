## Jessé e Norton

## O que é?

É um problema em que você tem que modificar muitos métodos de uma classe que não fazem parte da função principal da classe.

## Como ocorre?

Ocorre frequentemente devido a um código “pobre” ou que possui uma estrutura ruim ou devido a programação de copiar e colar.

## Qual o problema?

Prejudica a legibilidade do código e dificulta também a manutenção do mesmo, além de deixar o código mais propenso a erros.

## Exemplo:

Neste exemplo a classe "Funcionario" está sendo usada para imprimir o Relatório Salário e o Relatório Ferias, funções que não fazem parte da função principal da classe.

```java
public class Funcionario {

    private String nome;
    private double salarioBase;
    private int diasTrabalhados;

    public Funcionario(String nome, double salarioBase, int diasTrabalhados) {
        this.nome = nome;
        this.salarioBase = salarioBase;
        this.diasTrabalhados = diasTrabalhados;
    }

    // Método responsável por calcular o salário
    public double calcularSalario() {
        return salarioBase * 1.2; // Inclui um bônus de 20%
    }

    public int calcularFerias() {
        return diasTrabalhados / 12;
    }

    // Método responsável por imprimir um relatório simples de salário
    public void imprimirRelatorioSalario() {
        System.out.println(
            "Relatório de Salário de " + nome + ": " + calcularSalario()
        );
    }

    // Novo requisito: agora precisamos imprimir um relatório de férias
    public void imprimirRelatorioFerias() {
        System.out.println(
            "Relatório de Férias de " +
            getNome() +
            ": " +
            calcularFerias() +
            " dias"
        );
    }
}
```

## Solução

Após a refatoração, separamos o comportamento divergente da classe usando o método "Extract Class", assim criamos uma interface chamada "Relatorio" para ser o modelo para as duas classes que criamos para imprimir os relatórios, a classe "RelatorioSalario" e "RelatorioFerias".

```java
public class Funcionario {

    private String nome;
    private double salarioBase;
    private int diasTrabalhados;

    public Funcionario(String nome, double salarioBase, int diasTrabalhados) {
        this.nome = nome;
        this.salarioBase = salarioBase;
        this.diasTrabalhados = diasTrabalhados;
    }

    // Método responsável por calcular o salário
    public double calcularSalario() {
        return salarioBase * 1.2; // Inclui um bônus de 20%
    }

    public int calcularFerias() {
        return diasTrabalhados / 12;
    }
}

public interface Relatorio {
    void imprimir();
}

public class RelatorioSalario implements Relatorio {

    private Funcionario funcionario;

    public RelatorioSalario(Funcionario funcionario) {
        this.funcionario = funcionario;
    }

    @Override
    public void imprimir() {
        System.out.println(
            "Relatório de Salário de " +
            funcionario.getNome() +
            ": " +
            funcionario.calcularSalario()
        );
    }
}

public class RelatorioFerias implements Relatorio {

    private Funcionario funcionario;

    public RelatorioFerias(Funcionario funcionario) {
        this.funcionario = funcionario;
    }

    @Override
    public void imprimir() {
        System.out.println(
            "Relatório de Férias de " +
            funcionario.getNome() +
            ": " +
            funcionario.calcularFerias() +
            " dias"
        );
    }
}

public class Main {

    public static void main(String[] args) {
        Funcionario funcionario = new Funcionario("João", 3500.0, 300);

        Relatorio relatorioSalario = new RelatorioSalario(funcionario);
        relatorioSalario.imprimir();

        Relatorio relatorioFerias = new RelatorioFerias(funcionario);
        relatorioFerias.imprimir();
    }
}
```

## Arthur e Sam
# Documento de Refatoração de Código com Divergent Change

**Divergent Change (Mudança Divergente)** ocorre quando uma classe precisa ser alterada para atender a diferentes tipos de mudanças, como lógica de negócio, atualização de estoque e envio de notificações. Esse problema geralmente indica que a classe tem múltiplas responsabilidades, dificultando a manutenção e introduzindo complexidade desnecessária.

---

## Código Original

```python
class ProcessadorDePedido:
    def __init__(self, pedido, estoque, notificacao):
        self.pedido = pedido
        self.estoque = estoque
        self.notificacao = notificacao

    def processar_pedido(self):
        print("Processando pedido:", self.pedido)
        for item in self.pedido['itens']:
            self.estoque.atualizar_estoque(item['produto_id'], -item['quantidade'])
        self.notificacao.enviar_email(self.pedido['email_cliente'], "Seu pedido foi processado!")
```
## Problemas Identificados

**Divergent Change**: A classe precisa ser alterada sempre que houver mudanças na lógica de estoque ou notificação.

**Inchaço (Bloater)**: A classe está sobrecarregada com múltiplas responsabilidades.

**Acoplamento**: A lógica de estoque e notificação estão fortemente acopladas ao processamento de pedidos.

## Código Refatorado

```python
Copiar código
class GerenciadorDeEstoque:
    def __init__(self, estoque):
        self.estoque = estoque

    def atualizar_estoque(self, itens):
        for item in itens:
            self.estoque.atualizar_estoque(item['produto_id'], -item['quantidade'])

class Notificacao:
    def enviar_notificacao_pedido(self, email):
        print(f"Enviando e-mail para {email}: Seu pedido foi processado!")

class ProcessadorDePedido:
    def __init__(self, pedido, gerenciador_estoque, notificacao):
        self.pedido = pedido
        self.gerenciador_estoque = gerenciador_estoque
        self.notificacao = notificacao

    def processar_pedido(self):
        print("Processando pedido:", self.pedido)
        self.gerenciador_estoque.atualizar_estoque(self.pedido['itens'])
        self.notificacao.enviar_notificacao_pedido(self.pedido['email_cliente'])