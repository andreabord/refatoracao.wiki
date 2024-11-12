# O que é? 
Incomplete Library é um code smell que ocorre quando uma biblioteca ou API não fornece todos os métodos necessários para o uso adequado, forçando o desenvolvedor a criar métodos adicionais ou adaptadores fora da biblioteca. Isso leva a uma dependência excessiva entre o código do usuário e uma implementação parcial da biblioteca, que precisa ser estendida para cumprir todas as necessidades da aplicação.

# Como ocorre?  
Esse problema ocorre quando uma biblioteca não expõe métodos críticos que facilitariam o uso adequado dela. O desenvolvedor acaba criando métodos adicionais em seu próprio código para realizar tarefas complementares, em vez de poder contar com uma interface completa da biblioteca. Como resultado, o código se torna mais acoplado e dependente dessas adaptações externas.

# Qual o problema?
Ao criar métodos fora da biblioteca para realizar operações que a própria biblioteca deveria fornecer, o código fica fragmentado e acoplado a essas soluções externas. Isso torna o design menos intuitivo, dificulta a manutenção e aumenta o risco de erros, especialmente se a biblioteca for modificada ou substituída no futuro.

# Exemplo:
No exemplo abaixo, a classe `GerenciadorDeDados` utiliza `BibliotecaExterna`, que não fornece um método para buscar um item específico. Para contornar essa limitação, foi criado um método externo `buscar_dado_especifico`, que tenta localizar um item na lista de dados fornecida pela biblioteca.

```python
# Biblioteca externa incompleta
class BibliotecaExterna:
    def __init__(self):
        self.dados = ["item1", "item2", "item3"]

    def buscar_dados(self):
        return self.dados

# Método adicional fora da biblioteca
def buscar_dado_especifico(biblioteca, item):
    dados = biblioteca.buscar_dados()
    return item if item in dados else None

# Classe de uso
class GerenciadorDeDados:
    def __init__(self):
        self.biblioteca = BibliotecaExterna()

    def buscar_dado(self, item):
        return buscar_dado_especifico(self.biblioteca, item)

gerenciador = GerenciadorDeDados()
print(gerenciador.buscar_dado("item2"))  # Saída: item2
```

# Como resolver?
A solução para esse problema é a refatoração **Introduce Foreign Method** (Introduzir Método Estrangeiro), que consiste em adicionar métodos complementares em nosso código para preencher as lacunas da biblioteca, mas mantê-los integrados diretamente na classe de uso, sem depender de métodos externos dispersos. Isso evita que outros elementos do código principal precisem conhecer a lógica específica da biblioteca incompleta, centralizando a solução no contexto de onde ela é realmente utilizada.

# Refatoração do exemplo:
Após o refatoramento, `GerenciadorDeDados` possui o método adicional `buscar_dado_especifico` diretamente na classe, utilizando o método da biblioteca de forma encapsulada.

```python
class GerenciadorDeDados:
    def __init__(self):
        self.biblioteca = BibliotecaExterna()

    # Método estrangeiro introduzido na classe de uso
    def buscar_dado(self, item):
        dados = self.biblioteca.buscar_dados()
        return item if item in dados else None

gerenciador = GerenciadorDeDados()
print(gerenciador.buscar_dado("item2"))  # Saída: item2
```

**Benefícios:**  
1. **Encapsulamento da lógica:** A lógica adicional necessária para utilizar a biblioteca fica encapsulada diretamente na classe de uso, evitando a dispersão de métodos auxiliares.
2. **Redução de dependências externas:** Evita-se a necessidade de manter métodos externos dispersos, facilitando a leitura e a manutenção do código.
3. **Facilidade de manutenção:** Caso a biblioteca seja atualizada, o método complementar pode ser ajustado diretamente na classe de uso, sem impacto em outras partes do código.

# Referências:  
- FOWLER, Martin. *Refactoring: Improving the Design of Existing Code*. 2ª ed. Estados Unidos da América: Pearson Education, 2019.
- INCOMPLETE LIBRARY. Disponível em: [Refactoring Guru](https://refactoring.guru/smells/incomplete-library). Acesso em: 12 nov. 2024.