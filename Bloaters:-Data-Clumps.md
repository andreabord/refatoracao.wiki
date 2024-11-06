* O que São data Clumps:

Em resumo, são variáveis que se repetem durante o código, mas que poderiam ser alteradas por um objeto. Essa alteração pode ajudar na manutenção e prevenção de erros por conta de uma repetição sem necessidade dessas variáveis

* Exemplo sem a refatoração: 

```python
def registrar_usuario(nome, sobrenome, idade, email):
    pass

def exibir_usuario(nome, sobrenome, idade, email):
    print(f"{nome} {sobrenome}, {idade} anos - {email}")

nome = "Maria"
sobrenome = "Silva"
idade = 30
email = "maria.silva@example.com"

registrar_usuario(nome, sobrenome, idade, email)
exibir_usuario(nome, sobrenome, idade, email)
```

Nesse exemplos podemos verificar que o código está com variáveis repetidas em diferentes métodos. Agora mostraremos o código corrigido, usando o encapsulamento de uma classe.

* Código refatorado: 

```python
class Produto:
    def __init__(self, nome, preco, quantidade, desconto):
        self.nome = nome
        self.preco = preco
        self.quantidade = quantidade
        self.desconto = desconto
        

def calcular_total(produto):
    pass

def exibir_produto(produto):
    print(f"{produto.nome}: R${produto.preco} - {produto.quantidade} unidades - {produto.desconto}% de desconto")
    
produto = Produto("Camiseta", 50, 3, 10)
calcular_total(produto)
exibir_produto(produto)
```
