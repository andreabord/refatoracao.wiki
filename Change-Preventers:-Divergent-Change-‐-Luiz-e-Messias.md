# O que é?
Divergent Change ocorre quando uma única classe sofre modificações frequentes por diferentes razões. Ou seja, toda vez que uma nova funcionalidade ou uma mudança específica precisa ser implementada, vários métodos da mesma classe precisam ser alterados. Esse padrão de mudança sugere que a classe acumula responsabilidades demais, cada uma com diferentes motivos para mudanças.

# Como ocorre?
Esse problema surge quando uma classe concentra funcionalidades que deveriam estar distribuídas em diferentes classes. Por exemplo, uma classe que lida tanto com lógica de negócios quanto com apresentação. Cada vez que um aspecto da aplicação muda, como regras de negócios ou requisitos de apresentação, várias partes da mesma classe precisam ser ajustadas, o que quebra o Princípio da Responsabilidade Única (Single Responsibility Principle).

# Qual o problema? 
Divergent Change torna a classe difícil de modificar e manter, pois qualquer mudança pequena exige alterações em múltiplos métodos. Esse excesso de responsabilidade em uma única classe aumenta a chance de introduzir erros, além de dificultar o trabalho de adaptação do código para novos requisitos. Em um sistema grande, isso pode gerar classes inchadas, difíceis de entender e testar.

# Exemplo:
Veja o exemplo abaixo, onde a classe `RelatorioCliente` gerencia tanto a geração de relatórios quanto a formatação de dados, acumulando múltiplas responsabilidades.

```python
class RelatorioCliente:
    def gerar_dados_cliente(self, cliente_id):
        # Simula a obtenção de dados do cliente
        return {"nome": "Carlos", "idade": 35, "email": "carlos@example.com"}
    
    def gerar_relatorio(self, cliente_id):
        dados = self.gerar_dados_cliente(cliente_id)
        relatorio = self.formatar_relatorio(dados)
        return relatorio
    
    def formatar_relatorio(self, dados):
        return f"Nome: {dados['nome']}\nIdade: {dados['idade']}\nEmail: {dados['email']}"
```

# Como resolver? 
Para resolver esse problema, o código pode ser refatorado usando **Extract Class**, presente no livro Refactoring, de Martin Fowler, extraindo as diferentes responsabilidades da classe `RelatorioCliente` e movendo-as para novas classes que se especializam em cada função. Assim, cada classe se torna mais coesa, e alterações podem ser feitas com menor risco de impactar outras funcionalidades.

# Refatoração do exemplo:

```python
class RepositorioCliente:
    def obter_dados_cliente(self, cliente_id):
        # Simula a obtenção de dados do cliente
        return {"nome": "Carlos", "idade": 35, "email": "carlos@example.com"}

class FormatadorRelatorio:
    def formatar(self, dados):
        return f"Nome: {dados['nome']}\nIdade: {dados['idade']}\nEmail: {dados['email']}"

class RelatorioCliente:
    def __init__(self, repositorio, formatador):
        self.repositorio = repositorio
        self.formatador = formatador

    def gerar_relatorio(self, cliente_id):
        dados = self.repositorio.obter_dados_cliente(cliente_id)
        return self.formatador.formatar(dados)
```

# Uso:
```python
repositorio = RepositorioCliente()
formatador = FormatadorRelatorio()
relatorio = RelatorioCliente(repositorio, formatador)

print(relatorio.gerar_relatorio(cliente_id=1))
# Saída:
# Nome: Carlos
# Idade: 35
# Email: carlos@example.com
```

Com essa refatoração, a responsabilidade pela obtenção de dados e pela formatação foi distribuída para classes dedicadas, mantendo `RelatorioCliente` focada em coordenar o processo. Isso torna o código mais modular e facilita futuras alterações sem impacto em outras responsabilidades.

# Referências: 
- FOWLER, Martin. *Refactoring: Improving the Design of Existing Code*. 2ª ed. Estados Unidos da América: Pearson Education, 2019.
- DIVERGENT CHANGE. Disponível em: [Refactoring Guru](https://refactoring.guru/smells/divergent-change). Acesso em: 12 nov. 2024.