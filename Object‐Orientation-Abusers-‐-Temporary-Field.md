* O que são Temporary Field

Em código, um Temporary Field é um campo de uma classe que só é necessário em certas condições ou contextos, mas que fica presente em todos os objetos daquela classe, mesmo quando não está sendo utilizado.

* Exemplo de Temporary Field: 

```python
class Pedido:
    def __init__(self, cliente, itens, codigo_desconto=None):
        self.cliente = cliente
        self.itens = itens
        self.codigo_desconto = codigo_desconto

    def aplicar_desconto(self):
        if self.codigo_desconto:
            print(f"Aplicando desconto com o código {self.codigo_desconto}")
        else:
            print("Sem desconto aplicado")

pedido1 = Pedido("Maria", ["Item1", "Item2"])
pedido2 = Pedido("João", ["Item3"], "DESC20")

pedido1.aplicar_desconto()
pedido2.aplicar_desconto()
```

O problema desse código é que o atributo codigo_desconto é um Temporary Field, isso porque só é utilizado quando um pedido tem desconto e quando ele não é necessário, ele fica na classe "Pedido" como um campo vazio, o que poderia causar uma confusão e tornar o código menos claro.

* Código refatorado

```python
class Desconto:
    def __init__(self, codigo):
        self.codigo = codigo

    def aplicar(self):
        print(f"Aplicando desconto com o código {self.codigo}")

class Pedido:
    def __init__(self, cliente, itens, desconto=None):
        self.cliente = cliente
        self.itens = itens
        self.desconto = desconto

    def aplicar_desconto(self):
        if self.desconto:
            self.desconto.aplicar()
        else:
            print("Sem desconto aplicado")

pedido1 = Pedido("Maria", ["Item1", "Item2"])
pedido2 = Pedido("João", ["Item3"], Desconto("DESC20"))

pedido1.aplicar_desconto()
pedido2.aplicar_desconto()
```

A estratégia de refatoração é a extração para uma classe auxiliar. movemos o código de desconto para uma classe separada chamada "Desconto", que será usada apenas quando necessária. 

