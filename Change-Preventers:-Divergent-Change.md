**Divergent Change** ocorre quando uma classe precisa ser alterada para atender a diferentes tipos de mudanças, como lógica de negócio, atualização de estoque e envio de notificações. Esse problema geralmente indica que a classe tem múltiplas responsabilidades, dificultando a manutenção e introduzindo complexidade desnecessária.

## Código Original

```python

class ProcessadorDePedido:
    def __init__(self, pedido, estoque, notificacao):
        self.pedido = pedido
        self.estoque = estoque
        self.notificacao = notificacao

    def processar_pedido(self):
        print("Processando pedido:", self.pedido)
        for item in self.pedido['itens']:
            self.estoque.atualizar_estoque(item['produto_id'], -item['quantidade'])
        self.notificacao.enviar_email(self.pedido['email_cliente'], "Seu pedido foi processado!")```

## Problemas Identificados

**Divergent Change**: A classe precisa ser alterada sempre que houver mudanças na lógica de estoque ou notificação.
**Inchaço (Bloater)**: A classe está sobrecarregada com múltiplas responsabilidades.
**Acoplamento**: A lógica de estoque e notificação estão fortemente acopladas ao processamento de pedidos.
Refatoração com Extração de Classes
Aplicamos a refatoração Extrair Classe (Extract Class) para separar as responsabilidades e melhorar a coesão do código. Abaixo, o código refatorado:

## Código Refatorado

```python

class GerenciadorDeEstoque:
    def __init__(self, estoque):
        self.estoque = estoque

    def atualizar_estoque(self, itens):
        for item in itens:
            self.estoque.atualizar_estoque(item['produto_id'], -item['quantidade'])

class Notificacao:
    def enviar_notificacao_pedido(self, email):
        print(f"Enviando e-mail para {email}: Seu pedido foi processado!")

class ProcessadorDePedido:
    def __init__(self, pedido, gerenciador_estoque, notificacao):
        self.pedido = pedido
        self.gerenciador_estoque = gerenciador_estoque
        self.notificacao = notificacao

    def processar_pedido(self):
        print("Processando pedido:", self.pedido)
        self.gerenciador_estoque.atualizar_estoque(self.pedido['itens'])
        self.notificacao.enviar_notificacao_pedido(self.pedido['email_cliente'])````

**Benefícios da Refatoração**
Redução de Acoplamento: Cada classe lida com uma única responsabilidade (estoque ou notificação).
Melhor Manutenção: Modificações no estoque ou nas notificações não afetam a classe principal.
Código mais Simples e Coeso: Facilita a leitura, testes e futuras alterações.