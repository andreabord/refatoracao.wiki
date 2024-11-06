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
class Usuario:
    def __init__(self, nome, sobrenome, idade, email):
        self.nome = nome
        self.sobrenome = sobrenome
        self.idade = idade
        self.email = email

def registrar_usuario(usuario):
    pass

def exibir_usuario(usuario):
    print(f"{usuario.nome} {usuario.sobrenome}, {usuario.idade} anos - {usuario.email}")

usuario = Usuario("Maria", "Silva", 30, "maria.silva@example.com")

registrar_usuario(usuario)
exibir_usuario(usuario)
```

* Explicação da Solução Refatorada - Encapsulamento de Dados

Na versão refatorada, a classe Usuario armazena todos os dados do usuário, eliminando a necessidade de passar várias variáveis para cada função. Agora, as funções registrar_usuario e exibir_usuario aceitam um único objeto usuario, que contém todas as informações. Isso simplifica o código e reduz a chance de inconsistências ou erros de dados.