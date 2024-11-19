Lazy Class:


Lazy Class é quando existe uma classe que tem poucas funções ou que não sejam úteis, fazendo com que a existência da classe não seja necessária.

Exemplo:
```python
class Autor:
    def __init__(self, nome, nacionalidade):
        self.nome = nome
        self.nacionalidade = nacionalidade


class Livro:
    def __init__(self, titulo, ano_publicacao, autor):
        self.titulo = titulo
        self.ano_publicacao = ano_publicacao
        self.autor = autor

    def exibir_detalhes(self):
        print(f"Título: {self.titulo}")
        print(f"Ano de Publicação: {self.ano_publicacao}")
        print(f"Autor: {self.autor.nome} ({self.autor.nacionalidade})")
```

Nesse caso, a classe Autor não precisaria existir. Podemos corrigir colocando os atributos do Autor diretamente no livro, sem afetar a funcionalidade do código, utilizando a refatoração **Inline Class**:
```python
class Livro:
    def __init__(self, titulo, ano_publicacao, nome_autor, nacionalidade_autor):
        self.titulo = titulo
        self.ano_publicacao = ano_publicacao
        self.nome_autor = nome_autor
        self.nacionalidade_autor = nacionalidade_autor

    def exibir_detalhes(self):
        print(f"Título: {self.titulo}")
        print(f"Ano de Publicação: {self.ano_publicacao}")
        print(f"Autor: {self.nome_autor} ({self.nacionalidade_autor})")
```