Switch statements são estruturas que utilizam o operador switch ou uma sequência de if-else para decidir qual trecho de código deve ser executado com base em uma condição. Esse padrão pode se tornar um “code smell” quando essas estruturas condicionais são usadas em excesso, o que torna o código mais difícil de entender e manter. Isso ocorre porque cada nova modificação ou adição de comportamento exige atualizações em várias instruções switch espalhadas pelo código, quebrando o princípio de centralização e clareza. 

Para resolver tal problemática, usa-se o polimorfismo, que permite que cada classe implemente a sua própria versão de um método, eliminando a necessidade de instruções condicionais. Com isso, o comportamento específico de cada classe é encapsulado em seus métodos, deixando o código mais organizado, flexível e fácil de manter.

**Exemplo** com switch statement:

```python
def verificar_desconto(categoria_produto, valor):
    if categoria_produto == "Tecnologia":
        return valor * 0.25  
    elif categoria_produto == "Casa e Móveis":
        return valor * 0.12 
    elif categoria_produto == "Ferramentas":
        return valor * 0.18
    else:
        return valor * 0.05
```

**Refatoração** usando **Replace Conditional with Polymorphism**: 

```python
class Produto:
    def calcular_desconto(self, preco):
        return preco * 0.05  # Desconto padrão de 5%

class Tecnologia(Produto):
    def calcular_desconto(self, preco):
        return preco * 0.25  # 25% de desconto 

class CasaMoveis(Produto):
    def calcular_desconto(self, preco):
        return preco * 0.12  # 12% de desconto
class Ferramentas(Produto):
    def calcular_desconto(self, preco):
        return preco * 0.18  # 18% de desconto

def calcular_desconto(categoria_produto, preco):
    categorias_produto = {
        "Tecnologia": Tecnologia(),
        "Casa e Móveis": CasaMoveis(), 
        "Ferramentas": Ferramentas()
    }
    
    produto = categorias_produto.get(categoria_produto, Produto())  # Usa Produto como padrão se a categoria não for encontrada
    return produto.calcular_desconto(preco)
```