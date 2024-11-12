## Arthur e Sam

## Inappropriate Intimacy

O Inappropriate Intimacy ocorre quando uma classe tem acesso excessivo aos detalhes internos de outra classe. Isso cria um forte acoplamento, dificultando a manutenção, pois mudanças em uma classe podem afetar diretamente outras que dependem desses detalhes.

**Explicação do Problema**
Esse code smell acontece quando uma classe conhece detalhes de implementação de outra, violando o princípio de encapsulamento. Em vez de interagir de forma abstrata, as classes ficam excessivamente dependentes uma da outra.

## Código Original
```python

class Estoque:
    def __init__(self):
        self.produtos = {}

    def adicionar_produto(self, id_produto, quantidade):
        self.produtos[id_produto] = quantidade

    def atualizar_estoque(self, id_produto, quantidade):
        self.produtos[id_produto] += quantidade


class ProcessadorDePedido:
    def __init__(self, pedido, estoque):
        self.pedido = pedido
        self.estoque = estoque

    def processar_pedido(self):
        print("Processando pedido:", self.pedido)
        for item in self.pedido['itens']:
            produto_id = item['produto_id']
            quantidade = item['quantidade']
            self.estoque.produtos[produto_id] = self.estoque.produtos.get(produto_id, 0) - quantidade # Acesso direto aos detalhes internos
```

## Problemas Identificados
**Inappropriate Intimacy**: O ProcessadorDePedido tem acesso direto à estrutura interna de Estoque, violando o encapsulamento.

**Acoplamento excessivo**: A classe ProcessadorDePedido depende muito da implementação interna de Estoque, o que torna o código difícil de manter.

## Refatoração

A refatoração utilizada para resolver o Inappropriate Intimacy é "**Encapsular Campo**". O problema ocorre quando uma classe acessa diretamente os detalhes internos de outra, violando o encapsulamento.
Para resolver esse problema, movemos a responsabilidade de atualização do estoque para a classe Estoque, criando um método público para manipulação do estoque de forma adequada, sem acessar diretamente os dados internos.

## Código Refatorado
```python

class Estoque:
    def __init__(self):
        self.produtos = {}

    def adicionar_produto(self, id_produto, quantidade):
        self.produtos[id_produto] = quantidade

    def atualizar_estoque(self, id_produto, quantidade):
        self.produtos[id_produto] = self.produtos.get(id_produto, 0) + quantidade  # Método público para manipulação do estoque


class ProcessadorDePedido:
    def __init__(self, pedido, estoque):
        self.pedido = pedido
        self.estoque = estoque

    def processar_pedido(self):
        print("Processando pedido:", self.pedido)
        for item in self.pedido['itens']:
            produto_id = item['produto_id']
            quantidade = item['quantidade']
            self.estoque.atualizar_estoque(produto_id, -quantidade)  # Usando o método público adequado
```
## Explicação da Refatoração
Agora, o ProcessadorDePedido não precisa mais acessar diretamente os dados internos de Estoque. Ele chama o método atualizar_estoque, que é um método público de Estoque, para manipular o estoque. Isso reduz o acoplamento entre as classes, melhora a manutenção e facilita futuras alterações no código.