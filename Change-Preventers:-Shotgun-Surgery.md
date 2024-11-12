Shotgun Surgery:


A situação chamada de shotgun surgery ocorre quando um código passa a necessitar de muitas mudanças em vários locais diferentes, que não deveriam precisar ser mudados de tal maneira, fazendo com que o programador precise fazer uma “cirurgia” generalizada para qualquer pequena implementação ou alteração.

Exemplo:
```python
class ClienteComum:
    def __init__(self, nome):
        self.nome = nome

    def calcular_desconto(self, valor):
        # lógica de desconto para cliente comum
        return valor * 0.95  # 5% de desconto


class ClienteVIP:
    def __init__(self, nome):
        self.nome = nome

    def calcular_desconto(self, valor):
        # lógica de desconto para cliente VIP
        return valor * 0.90  # 10% de desconto


class ClienteEstudante:
    def __init__(self, nome):
        self.nome = nome

    def calcular_desconto(self, valor):
        # lógica de desconto para cliente estudante
        return valor * 0.85  # 15% de desconto
```


Nesse caso, para mudar a maneira que o desconto é calculado, seria necessário alterar todas as classes em que o desconto ocorre. Para resolver o problema, podemos centralizar a lógica do desconto:
```python
class Cliente:
    def __init__(self, nome, percentual_desconto):
        self.nome = nome
        self.percentual_desconto = percentual_desconto

    def calcular_desconto(self, valor):
        # lógica de desconto centralizada
        return valor * (1 - self.percentual_desconto)


class ClienteComum(Cliente):
    def __init__(self, nome):
        super().__init__(nome, 0.05)  # 5% de desconto para cliente comum


class ClienteVIP(Cliente):
    def __init__(self, nome):
        super().__init__(nome, 0.10)  # 10% de desconto para cliente VIP


class ClienteEstudante(Cliente):
    def __init__(self, nome):
        super().__init__(nome, 0.15)  # 15% de desconto para cliente estudante
```