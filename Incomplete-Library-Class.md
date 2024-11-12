# O que é?
O problema de Incomplete Library Class ocorre quando você está utilizando uma biblioteca externa que não fornece todos os métodos ou funcionalidades de que precisa. Esse problema é comum ao trabalhar com classes de bibliotecas de terceiros, onde não se pode modificar o código original para adicionar os métodos necessários.
# Qual o problema?
A limitação impede que você estenda a funcionalidade conforme necessário diretamente dentro da classe original. Isso pode levar a várias gambiarras ou soluções alternativas ineficientes, como escrever métodos externos adicionais, que podem aumentar a complexidade do código.

## Exemplo:
O problema com a classe Caixa é que ela é incompleta para algumas necessidades comuns. Ela permite adicionar e remover valores do saldo, mas não fornece funcionalidades adicionais que podem ser úteis para trabalhar com o saldo, como verificar se o saldo é positivo, negativo, ou até mesmo zero.
```python
class Caixa:
    def __init__(self, saldo):
        self.saldo = saldo
    
    def adicionar(self, valor):
        self.saldo += valor
    
    def remover(self, valor):
        self.saldo -= valor

```
# Resolvendo com Introduce Foreign Method
O refatoramento Introduce Foreign Method oferece uma solução prática. Esse método consiste em criar um método auxiliar na própria aplicação para implementar a funcionalidade faltante, sem modificar a biblioteca original.
```python
def saldo_positivo(caixa):
    return caixa.saldo > 0

if saldo_positivo(caixa):
    print("O saldo é positivo.")
else:
    print("O saldo é negativo ou zero.")
```

