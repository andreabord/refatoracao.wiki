# O que é?
Refused Bequest é um problema que ocorre quando uma subclasse herda uma superclasse, mas não utiliza (ou evita) muitos dos métodos ou propriedades herdadas. Isso cria uma estrutura de herança inadequada, onde a subclasse não é realmente uma "especialização" da superclasse
# Como ocorre?
Esse problema ocorre quando a subclasse herda métodos que não são necessários para suas funções. Isso indica que a relação entre essas classes não deveria ser de herança, pois a subclasse evita usar o que herdou.

# Qual o problema?
Quando há herança inadequada, o design do código se torna confuso e difícil de manter. A subclasse acaba sobrecarregada com métodos que não fazem sentido no seu contexto, resultando em um código de baixa coesão e menos intuitivo.
# Exemplo:

# Como resolver?

```python
class Funcionario:
 def _init__(self, salario):
  self.salario = salario
 def calcula_salario(self):
  print(f"Calculando salário: {self.salario}")
 def aplica_bonus(self):
  print("Aplicando bônus para funcionário")
 def relatorio_desempenho (self):
  print("Relatório de desempenho do funcionário")
class Estagiario:
 def __init__(self, salario):
  self.funcionario = Funcionario(salario)
 def calcula_salario(self):
  self.funcionario.calcula_salario()

# Exemplo de uso
estagiario = Estagiario(1500.0)
estagiario.calcula_salario()

```