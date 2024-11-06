* O que São data Clumps:

Em código, Data Clumps são grupos de variáveis que aparecem repetidamente juntas em várias partes, mas que poderiam ser organizadas em uma estrutura única, como um objeto.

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

Neste exemplo, temos as funções registrar_usuario e exibir_usuario, que recebem várias variáveis relacionadas ao usuário: nome, sobrenome, idade e email. A repetição dessas variáveis torna o código mais propenso a erros, o problema é que a repetição de variáveis relacionadas cria um Data Clump e torna o código mais suscetível a erros, especialmente se os dados de um usuário precisarem ser alterados ou transferidos para outra função.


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

* Resumo: 

Em resumo os Data Clumps são variáveis que se repetem sem necessidade durante o código, como mostrado no exemplo. Essas variáveis podem ser combinadas e formar um objeto, como feito no segundo exemplo 