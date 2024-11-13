## O que é Middle Man?

O "Middle Man" (ou "Homem do Meio") é um code smell que aparece quando uma classe se limita a repassar tarefas a outra, sem agregar nenhuma funcionalidade real. Ela atua como uma intermediária, tornando o código mais complicado do que precisa ser, pois não contribui de forma significativa. Esse tipo de problema surge quando criamos muitas camadas de classes que acabam servindo apenas para redirecionar métodos, o que torna o código mais difícil de ler e entender.

```python

class Endereco:
    def __init__(self, rua, cidade):
        self.rua = rua
        self.cidade = cidade

    def obter_endereco_completo(self):
        return f"{self.rua}, {self.cidade}"


class Pessoa:
    def __init__(self, nome, endereco):
        self.nome = nome
        self.endereco = endereco

    def obter_endereco(self):
        return self.endereco.obter_endereco_completo()


class Empresa:
    def __init__(self, ceo):
        self.ceo = ceo

    def obter_endereco_ceo(self):
        return self.ceo.obter_endereco()

```

Neste exemplo, a classe Empresa serve apenas para redirecionar o pedido de endereço do CEO, assim como a classe Pessoa, que apenas passa a chamada para o método de Endereco. Isso gera um excesso de intermediários que tornam o código menos eficiente e mais confuso.

## Refatoração

Para resolver esse problema, podemos remover os métodos intermediários e acessar diretamente as informações necessárias. (_**Remove Middle Man**_) https://refactoring.guru/remove-middle-man

```python

class Endereco:
    def __init__(self, rua, cidade):
        self.rua = rua
        self.cidade = cidade

    def obter_endereco_completo(self):
        return f"{self.rua}, {self.cidade}"


class Pessoa:
    def __init__(self, nome, endereco):
        self.nome = nome
        self.endereco = endereco


# Acesso direto ao endereço do CEO
endereco_ceo = ceo.endereco.obter_endereco_completo()
```

## Correção

Com a refatoração, eliminamos os métodos de delegação obter_endereco e obter_endereco_ceo, que estavam ali apenas para repassar informações. Agora, o código fica mais claro e direto, sem classes ou métodos desnecessários que dificultam a leitura e a manutenção.
Código feito por nós, com base nos códigos neste repositório: https://luzkan.github.io/smells/middle-man.
