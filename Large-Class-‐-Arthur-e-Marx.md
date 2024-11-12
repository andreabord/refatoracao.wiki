# Large Class
 
## O que são Large Class?

"Large Class" é um problema que ocorre quando uma única classe no código está fazendo coisas demais. Imagine que você tem um personagem de videogame, e dentro de uma mesma classe você coloca código para movimento, ataque, vida, experiência, inventário, armas, armaduras, e até pontuação. Isso seria uma "Large Class".

```python
class UserAccount:
    def __init__(self, username, email, password, balance, transaction_history):
        self.username = username
        self.email = email
        self.password = password
        self.balance = balance
        self.transaction_history = transaction_history

    def add_transaction(self, transaction):
        self.transaction_history.append(transaction)

    def get_balance(self):
        return self.balance

    def send_email_notification(self, message):
        # Lógica para enviar email
        print(f"Email enviado para {self.email}: {message}")

    def save_to_database(self):
        # Lógica para salvar o usuário no banco de dados
        print("Usuário salvo no banco de dados.")
```

## Solução

Vamos aplicar o Princípio da Responsabilidade Única e separar as responsabilidades em classes menores:

Classe UserAccount: Vamos manter apenas os dados básicos do usuário, como nome, email e senha.

Classe TransactionManager: Vai gerenciar o saldo e histórico de transações.

Classe NotificationService: Vai cuidar de notificações, como enviar emails.

Classe DatabaseService: Vai ser responsável por salvar os dados no banco.

```python

class UserAccount:
    def __init__(self, username, email, password):
        self.username = username
        self.email = email
        self.password = password

class TransactionManager:
    def __init__(self):
        self.balance = 0
        self.transaction_history = []

    def add_transaction(self, amount):
        self.transaction_history.append(amount)
        self.balance += amount

    def get_balance(self):
        return self.balance

class NotificationService:
    def __init__(self, email):
        self.email = email

    def send_email_notification(self, message):
        # Lógica para enviar email
        print(f"Email enviado para {self.email}: {message}")

class DatabaseService:
    def save_user(self, user):
        # Lógica para salvar o usuário no banco de dados
        print(f"Usuário {user.username} salvo no banco de dados.")

```

## Explicação

Nesse caso usamos o método _**Extract Class**_,https://refactoring.guru/extract-class separando as diversas responsabilidades da nossa classe principal, em diversas classes menores, como por exemplo, separamos a funcionalidade de adicionar transação da classe inicial do usuário em um classe específica para transações, depois de toda a refatoração, nossa classe inicial está servindo para guardas os valores do usuário, e as outras classes, cada uma tem uma responsabilidade separada, usando também os dados do usuário