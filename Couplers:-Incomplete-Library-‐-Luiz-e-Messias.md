# O que é? 
Incomplete Library é um code smell que ocorre quando uma biblioteca ou API não oferece toda a funcionalidade necessária para seu uso adequado, forçando os desenvolvedores a implementarem funcionalidades complementares ou adaptadores. Essa limitação resulta em acoplamento desnecessário, pois o código precisa depender de lógica externa para estender ou adaptar a biblioteca.

# Como ocorre?  
Esse problema aparece quando uma biblioteca não expõe diretamente certos métodos ou operações essenciais para uma funcionalidade. Ao invés de uma biblioteca resolver todos os casos de uso relacionados ao seu propósito, os desenvolvedores acabam criando classes auxiliares, extensões ou “workarounds” que aumentam o acoplamento com a biblioteca. Com isso, o código fica mais difícil de entender e refatorar, além de se tornar mais propenso a erros, caso a biblioteca sofra alterações.

# Qual o problema? 
Quando uma biblioteca é incompleta, o design do código que a utiliza fica fragmentado, e a lógica de negócio pode ser dispersa em várias classes ou métodos de adaptação. Isso gera acoplamento entre o código principal e a lógica suplementar necessária para contornar as limitações da biblioteca. Além disso, se a biblioteca for atualizada ou descontinuada, a dependência de classes adaptadoras externas torna a manutenção do código mais complicada e arriscada.

# Exemplo:
No exemplo abaixo, a classe `GerenciadorDeDados` utiliza uma biblioteca externa `BibliotecaExterna`, mas precisa de uma classe adaptadora `AdaptadorBiblioteca` para expor métodos de busca específicos que a biblioteca não oferece.

```python
# Biblioteca externa incompleta
class BibliotecaExterna:
    def __init__(self):
        self.dados = ["item1", "item2", "item3"]

    def buscar_dados(self):
        return self.dados

# Adaptador para estender funcionalidades da biblioteca
class AdaptadorBiblioteca:
    def __init__(self, biblioteca):
        self.biblioteca = biblioteca

    def buscar_dado_especifico(self, item):
        dados = self.biblioteca.buscar_dados()
        return item if item in dados else None

# Classe de uso que depende do adaptador
class GerenciadorDeDados:
    def __init__(self):
        self.adaptador = AdaptadorBiblioteca(BibliotecaExterna())

    def buscar_dado(self, item):
        return self.adaptador.buscar_dado_especifico(item)

gerenciador = GerenciadorDeDados()
print(gerenciador.buscar_dado("item2"))  # Saída: item2
```

# Como resolver?  
A solução é preferencialmente evitar o uso da biblioteca incompleta ou substituir por outra mais completa e robusta. Caso isso não seja possível, um refatoramento como **Encapsulate Adapter** permite gerenciar o uso do adaptador de forma mais coesa. Esse padrão encapsula o adaptador e qualquer lógica suplementar dentro de uma nova classe, de forma que o código principal não dependa diretamente do adaptador.

# Refatoração do exemplo:
Após o refatoramento, o `GerenciadorDeDados` realiza as operações necessárias sem expor diretamente a `BibliotecaExterna` ou seu adaptador.

```python
# Classe de encapsulamento com adaptador interno
class GerenciadorDeDados:
    def __init__(self):
        self.biblioteca = BibliotecaExterna()

    def buscar_dado(self, item):
        dados = self.biblioteca.buscar_dados()
        return item if item in dados else None

gerenciador = GerenciadorDeDados()
print(gerenciador.buscar_dado("item2"))  # Saída: item2
```

**Benefícios:**  
1. **Redução de acoplamento:** A lógica do adaptador fica encapsulada dentro da classe de uso, evitando que o código principal dependa da estrutura da biblioteca incompleta.
2. **Facilidade de manutenção:** Caso a biblioteca seja atualizada ou substituída, as adaptações podem ser ajustadas sem afetar o restante do código.
3. **Código mais limpo e coeso:** O design se torna mais intuitivo, já que a responsabilidade de adaptação fica confinada dentro de uma única classe.

# Referências: 
- FOWLER, Martin. *Refactoring: Improving the Design of Existing Code*. 2ª ed. Estados Unidos da América: Pearson Education, 2019.
- INCOMPLETE LIBRARY. Disponível em: [Refactoring Guru](https://refactoring.guru/smells/incomplete-library). Acesso em: 12 nov. 2024.