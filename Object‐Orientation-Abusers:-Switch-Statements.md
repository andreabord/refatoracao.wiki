Aqui está o modelo sobre o code smell **Switch Statements**, com uma solução baseada no trabalho de Martin Fowler:

---

**Object‐Orientation Abusers: Switch Statements**

**O que é?**  
Switch Statements, ou declarações de seleção múltipla, é um problema que ocorre quando várias operações distintas são tratadas com uma estrutura de controle `switch`, `if-else` ou `case`, com diferentes blocos de código para cada opção. Esse padrão indica que o código está tomando decisões baseadas em valores ou tipos, o que quebra o princípio de orientação a objetos de "Tell, Don’t Ask" (Diga, Não Pergunte).

**Como ocorre?**  
Esse problema ocorre quando uma classe usa uma estrutura condicional para determinar o comportamento baseado em um tipo ou estado específico, geralmente representado por uma enumeração ou campo constante. Com isso, o código fica fragmentado e de difícil manutenção, pois a cada novo tipo ou condição, o `switch` ou `if-else` precisa ser modificado.

**Qual o problema?**  
O uso extensivo de `switch` statements compromete o design orientado a objetos ao centralizar o controle do comportamento em um único ponto, ao invés de distribuir a responsabilidade para classes especializadas. Isso leva a um código menos flexível e mais difícil de escalar, já que qualquer mudança nas condições exige uma atualização na estrutura condicional, além de reduzir a coesão e a reutilização de código.

**Exemplo:**
Veja o exemplo abaixo, onde uma estrutura `switch` determina o comportamento baseado no tipo de empregado:

```python
class Empregado:
    def __init__(self, tipo, nome):
        self.tipo = tipo
        self.nome = nome
    
    def calcular_salario(self):
        if self.tipo == "Vendedor":
            return self.calcular_salario_vendedor()
        elif self.tipo == "Gerente":
            return self.calcular_salario_gerente()
        else:
            raise ValueError("Tipo de empregado desconhecido")

    def calcular_salario_vendedor(self):
        return f"Salário do vendedor {self.nome}"

    def calcular_salario_gerente(self):
        return f"Salário do gerente {self.nome}"
```

**Como resolver?**  
A solução recomendada é substituir a estrutura condicional `switch` ou `if-else` por uma hierarquia de classes, onde cada tipo específico de empregado herda de uma superclasse `Empregado` e implementa seu próprio método `calcular_salario`. Essa técnica é chamada de **Replace Conditional with Polymorphism**, descrita por Martin Fowler no livro *Refactoring*.

**Refatoração do exemplo:**

```python
class Empregado:
    def __init__(self, nome):
        self.nome = nome

    def calcular_salario(self):
        raise NotImplementedError("Subclasses devem implementar este método.")

class Vendedor(Empregado):
    def calcular_salario(self):
        return f"Salário do vendedor {self.nome}"

class Gerente(Empregado):
    def calcular_salario(self):
        return f"Salário do gerente {self.nome}"
```

**Uso:**
```python
vendedor = Vendedor("Carlos")
gerente = Gerente("Ana")

print(vendedor.calcular_salario())  # Saída: Salário do vendedor Carlos
print(gerente.calcular_salario())   # Saída: Salário do gerente Ana
```

Agora, a lógica para cada tipo de empregado está encapsulada em uma classe específica, tornando o código mais modular, coeso e fácil de manter.

**Referências:**  
- FOWLER, Martin. *Refactoring: Improving the Design of Existing Code*. 2ª ed. Estados Unidos da América: Pearson Education, 2019.
- SWITCH STATEMENTS. Disponível em: [Refactoring Guru](https://refactoring.guru/smells/switch-statements). Acesso em: 12 nov. 2024.