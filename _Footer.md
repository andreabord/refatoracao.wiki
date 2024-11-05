`##Exemplo sem refatoração: 

def registrar_usuario(nome, sobrenome, idade, email):
    pass

def exibir_usuario(nome, sobrenome, idade, email):
    print(f"{nome} {sobrenome}, {idade} anos - {email}")
## Aqui observamos uma repetição de variáveis, que pode causar valores incorretos e erros
    
nome = "Maria"
sobrenome = "Silva"
idade = 30
email = "maria.silva@example.com"

registrar_usuario(nome, sobrenome, idade, email)
exibir_usuario(nome, sobrenome, idade, email)    


## Agora vamos para um exemplo onde o código foi refatorado, o que evita a repetição e possíveis erros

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

## Em resumo, os Data Clumps são variáveis que se repetem, sem necessidade, durante o código, como mostrado no exemplo, essas variáveis podem ser combinadas e formar um objeto`