* O que são Comments? 

São code smells que se referrem ao uso errado dos comentarios em um código. Esse uso "errado" se refere muitas vezes ao uso excessivo ou inadequado desses comentários e pode sugerir que o código está muito complexo ou mal organizado. Não há problema em usar comentários, mas devem ser usados de forma coerente e organizada. 

* Exemplo sem a refatoração: 

```python
def processar_pedido(pedido):
    # Se o pedido está vazio, retorna erro
    if len(pedido.itens) == 0:
        return "Erro: pedido vazio"

    # Se o cliente é VIP, aplica desconto de 10%
    if pedido.cliente.eh_vip:
        pedido.aplicar_desconto(0.10)
        
    # Calcula o valor total dos itens
    total = sum(item.preco for item in pedido.itens)

    # Retorna o total com o imposto aplicado
    return total * 1.2  # 20% de imposto
```

Esse mau exemplo apresenta comentários excessivos e em alguns dos casos não eram necessários.


* Código refatorado: 

```python
def processar_pedido(pedido):
    if pedido_vazio(pedido):
        return "Erro: pedido vazio"
    
    if pedido.cliente.eh_vip:
        aplicar_desconto_vip(pedido)
    
    total = calcular_total(pedido)
    return aplicar_imposto(total)

def pedido_vazio(pedido):
    return len(pedido.itens) == 0

def aplicar_desconto_vip(pedido):
    pedido.aplicar_desconto(0.10)

def calcular_total(pedido):
    return sum(item.preco for item in pedido.itens)

def aplicar_imposto(valor):
    TAXA_IMPOSTO = 1.2  # 20% de imposto
    return valor * TAXA_IMPOSTO
```

* Explicação da Solução Refatorada - Extract Method

Essa técnica e usada para identificar partes do código em que tarefas específicas e transformá-las em funções com nomes descritivos. Isso faz com que a pessoa que lê o código tenha um melhor entendimento, sem a necessidade de comentários e explicações sobre o que cada parte faz.

