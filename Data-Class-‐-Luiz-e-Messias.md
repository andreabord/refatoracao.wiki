# O que é?
Uma Data Class é uma classe que armazena dados sem comportamentos significativos, composta principalmente de campos públicos com poucos métodos ou nenhum. Ela frequentemente surge quando os dados são organizados em classes sem encapsulamento, o que permite que outras partes do sistema acessem e modifiquem esses dados diretamente, resultando em um código difícil de manter e propenso a erros.
# Qual é o problema?
O problema com Data Classes está em que elas quebram o princípio de encapsulamento, um dos pilares da programação orientada a objetos. Quando uma classe é usada apenas como um conjunto de dados, com atributos públicos ou getters e setters sem controle, isso permite que outras classes acessem e modifiquem os dados diretamente. Esse acesso descontrolado aumenta a complexidade do sistema e dificulta o controle sobre a manipulação dos dados, além de tornar o código mais suscetível a erros e inconsistências.
## Exemplo:
Por exemplo uma classe Pedido que possui uma lista pública de itens. Por ser pública, qualquer código externo pode modificar essa lista sem passar por métodos controlados, o que compromete a integridade dos dados.
```python
class Pedido:
    def __init__(self):
        self.itens = [] 

pedido = Pedido()
pedido.itens.append("Item 1")
pedido.itens.append("Item 2")
pedido.itens.clear() 

print(pedido.itens)
```
# Solução:
Podemos resolver o problema utilizando o refatoramento Encapsulate Field(encapsular campo). Iremos encapsular a coleção itens, tornando-a privada e acessível apenas por métodos controlados. Esses métodos permitem que apenas o código autorizado faça alterações, garantindo que qualquer manipulação da lista siga as regras de negócio.
```python
class Pedido:
    def __init__(self):
        self._itens = [] 

    def adicionar_item(self, item):
        self._itens.append(item)

    def remover_item(self, item):
        if item in self._itens:
            self._itens.remove(item)

    def obter_itens(self):
        return self._itens.copy()

pedido = Pedido()
pedido.adicionar_item("Item 1")
pedido.adicionar_item("Item 2")
itens = pedido.obter_itens()
print(itens) 

itens.clear()
print(pedido.obter_itens())  
```