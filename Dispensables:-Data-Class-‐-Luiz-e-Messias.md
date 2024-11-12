# Dispensables: Data Class

# O que é?  
Data Class é um code smell que ocorre quando uma classe existe apenas para armazenar dados, sem comportamento associado. Ela geralmente contém apenas atributos públicos e é manipulada por outras classes ou funções que acessam diretamente esses dados. Esse modelo compromete o encapsulamento e não utiliza plenamente os princípios de design orientado a objetos.

# Como ocorre? 
Data Classes surgem quando uma classe é projetada apenas para conter dados, sem métodos que implementem a lógica associada a eles. No exemplo a seguir, a classe `Pedido` possui uma lista pública `itens`, que pode ser acessada e manipulada diretamente, o que compromete o controle sobre as operações realizadas nessa lista.

# Exemplo:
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

# Qual o problema?  
Ao permitir o acesso direto ao atributo `itens`, o código quebra o princípio de encapsulamento. Isso significa que qualquer parte do programa pode alterar a lista de `itens` diretamente, o que pode levar a alterações inesperadas, dificultando o controle e a rastreabilidade de modificações.

# Como resolver? 
Para resolver esse problema, usamos a refatoração **Encapsulate Record** (Encapsular Registro), presente no livro Refactoring, de Martin Fowler. Vamos tornar a coleção `itens` privada, acessível apenas por meio de métodos dedicados. Esses métodos permitem que alterações sigam regras específicas de negócio, aumentando a segurança e o controle sobre a manipulação dos dados.

# Refatoração do exemplo:
```python
class Pedido:
    def __init__(self):
        self._itens = []  # Encapsulando o campo

    def adicionar_item(self, item):
        self._itens.append(item)

    def remover_item(self, item):
        if item in self._itens:
            self._itens.remove(item)

    def obter_itens(self):
        # Retorna uma cópia da lista para evitar modificações externas diretas
        return self._itens.copy()

pedido = Pedido()
pedido.adicionar_item("Item 1")
pedido.adicionar_item("Item 2")
itens = pedido.obter_itens()
print(itens)  # Saída: ['Item 1', 'Item 2']

# Tentando modificar a lista diretamente
itens.clear()
print(pedido.obter_itens())  # Saída permanece: ['Item 1', 'Item 2']
```

**Explicação da refatoração:** 
Após a refatoração, a lista `_itens` está encapsulada e só pode ser modificada por meio dos métodos `adicionar_item` e `remover_item`, que garantem controle sobre as operações. O método `obter_itens` retorna uma cópia da lista, evitando modificações acidentais na coleção original.

**Benefícios:**  
1. **Encapsulamento:** As regras de negócio para adicionar e remover itens estão centralizadas na própria classe `Pedido`.
2. **Maior controle e segurança:** Qualquer modificação na lista `_itens` agora segue o fluxo controlado pela classe, evitando manipulações indesejadas.

# Referências:  
- FOWLER, Martin. *Refactoring: Improving the Design of Existing Code*. 2ª ed. Estados Unidos da América: Pearson Education, 2019.
- DATA CLASS. Disponível em: [Refactoring Guru](https://refactoring.guru/smells/data-class). Acesso em: 12 nov. 2024.