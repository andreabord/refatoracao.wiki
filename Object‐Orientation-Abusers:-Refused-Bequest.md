# O que é?
Refused Bequest é um problema que ocorre quando uma subclasse herda uma superclasse, mas não utiliza (ou evita) muitos dos métodos ou propriedades herdadas. Isso cria uma estrutura de herança inadequada, onde a subclasse não é realmente uma "especialização" da superclasse.
# Como ocorre?
Esse problema ocorre quando a subclasse herda métodos que não são necessários para suas funções. Isso indica que a relação entre essas classes não deveria ser de herança, pois a subclasse evita usar o que herdou.

# Qual o problema?
Quando há herança inadequada, o design do código se torna confuso e difícil de manter. A subclasse acaba sobrecarregada com métodos que não fazem sentido no seu contexto, resultando em um código de baixa coesão e menos intuitivo.
# Exemplo:
No caso do trecho de código a seguir, a classe Pinguim herda o método voar() que não faz sentido para ela.
```python
# Superclasse
class Ave:
    def __init__(self, nome):
        self.nome = nome
    
    def voar(self):
        print(f"{self.nome} está voando!")

# Subclasse que não deveria herdar `voar`
class Pinguim(Ave):
    def nadar(self):
        print(f"{self.nome} está nadando!")


```

# Como resolver?
O método voar() foi removido da subclasse Pinguim e a herança foi substituída por um objeto ComportamentoNado, que encapsula a funcionalidade de nadar.
A classe Pinguim agora delega a responsabilidade de nadar ao objeto ComportamentoNado e não herda mais métodos indesejados.
A solução a seguir é baseada na "Replace Subclass with Delegate" presente no livro Refactoring de Martin Fowler.
```python
class AveQueVoa:
    def __init__(self, nome):
        self.nome = nome

    def voar(self):
        print(f"{self.nome} está voando!")

class Pinguim:
    def __init__(self, nome):
        self.nome = nome
        self.comportamento_nado = ComportamentoNado()

    def nadar(self):
        self.comportamento_nado.nadar(self.nome)

class ComportamentoNado:
    @staticmethod
    def nadar(nome):
        print(f"{nome} está nadando!")

# Uso
pinguim = Pinguim("Pingu")
pinguim.nadar()

# Outro exemplo para ave que voa
passaro = AveQueVoa("Andorinha")
passaro.voar()

```
## Referências:
FOWLER, Martin. **Refactoring:** improving the desing of existing code. 2. ed. Estados Unidos da América: Pearson Education, 2019.
PRIMITIVE Obsession. Disponível em: https://refactoring.guru/smells/primitive-obsession. Acesso em: 05 nov. 2024.