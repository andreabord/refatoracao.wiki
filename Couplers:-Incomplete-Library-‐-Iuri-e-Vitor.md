Incomplete Library:


Ocorre quando uma biblioteca não consegue ser suficiente para o seu propósito e obriga o programador a utilizar recursos externos para complementá-la.

Exemplo:
```python
class Biblioteca:
    def __init__(self):
        self.livros = []

    def adicionar_livro(self, livro):
        self.livros.append(livro)
```
Neste exemplo, a biblioteca “Biblioteca” é incompleta, pois só possui o método “adicionar”. O problema pode ser resolvido completando as funcionalidades que a biblioteca deveria ter, utilizando a refatoração **Complete the Library**:
```python
class Biblioteca:
    def __init__(self):
        self.livros = []

    def adicionar_livro(self, livro):
        self.livros.append(livro)

    def remover_livro(self, livro):
        if livro in self.livros:
            self.livros.remove(livro)

    def listar_livros(self):
        return self.livros
```