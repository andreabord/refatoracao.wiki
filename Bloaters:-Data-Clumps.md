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
