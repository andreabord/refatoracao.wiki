# O que é?

O code smell **Duplicate Code** é um problema de codificação que se manifesta quando dois ou mais fragmentos de código são quase idênticos. O mesmo código pode ser encontrado:

* em dois ou mais métodos na mesma classe
* em duas ou mais subclasses do mesmo nível
* em duas  ou mais classes diferentes

Esse padrão é um sinal de que algo no design do código pode ser melhorado.


## Qual é o problema?

Pode tornar o código mais difícil de manter, mais custoso e pode aumentar o risco de falhas, pois: 

* Caso o código repetido precisar ser alterado, como um erro que precisa ser corrigido ou um novo recurso deve ser adicionado, seria necessário fazer isso em várias partes do sistema, o que demandaria mais esforços e consumiria mais tempo em termos de manutenção. 
* Alterações feitas em um trecho de código podem ser esquecidas em outra parte do sistema, podendo resultar em inconsistências, erros e falhas inesperadas.

## Exemplo: 

Todas as entidades de um sistema possuem algumas propriedades idênticas, como ‘’_**id**_’’ e os **_timestemps_** (_**createdAt, deletedAt e updatedAt**_). Além disso, para cada entidade existe uma classe _service_, a qual implementa métodos de _**CRUD**_ (_**create, read, update e delete**_), bem como métodos específicos do contexto da classe em questão.

Os blocos de código abaixo demonstram essa situação através de duas classes que representam duas entidades em um sistema (_**Customer**_ e **_Product_**) que possuem algumas propriedades idênticas, e duas classes que representam os _services_ correspondentes a cada entidade, que implementam métodos **_CRUD_** quase idênticos. 

* Entidades **Customer** e **Product**

```typescript
export class Customer {
  id: string;
  createdAt: Date;
  updatedAt: Date;
  name: string;
  email: string;
  address: {
    street: string;
    number: number;
    complement: number;
  };
  constructor(name: string, email: string) {
    this.id = Math.random().toString(36).substring(2);
    this.createdAt = new Date();
    this.updatedAt = new Date();
    this.name = name;
    this.email = email;
    this.address = {
      street: this.address.street,
      number: this.address.number,
      complement: this.address.complement,
    };
  }
}

```
```typescript
export class Product {
  id: string;
  createdAt: Date;
  updatedAt: Date;
  name: string;
  price: number;

  constructor(name: string, price: number) {
    this.id = Math.random().toString(36).substring(2);
    this.createdAt = new Date();
    this.updatedAt = new Date();
    this.name = name;
    this.price = price;
  }
}
```
***
* Services **Customer** e **Product**
```typescript
import { Customer } from "../entities/customer.entity";

export class CustomerService {
  private customers: Customer[] = [];

  createCustomer(customer: Customer): void {
    this.customers.push(customer);
    console.log("Cliente criado!");
  }

  readCustomer(id: string): Customer | undefined {
    return this.customers.find((customer) => customer.id === id);
  }

  updateCustomer(id: string, customer: Partial<Customer>): void {
    const index = this.customers.findIndex((customer) => customer.id === id);
    if (index !== -1) {
      this.customers[index] = { ...this.customers[index], ...customer };
      console.log("Cliente atualizado!", this.customers[index]);
    }
  }

  deleteCustomer(id: string): void {
    this.customers = this.customers.filter((customer) => customer.id !== id);
    console.log("Cliente deletado!", id);
  }
}
```
```typescript
import { Product } from "../entities/product.entity";

export class ProductService {
  private products: Product[] = [];

  createProduct(product: Product): void {
    this.products.push(product);
    console.log("Produto criado:", product);
  }

  readProduct(id: string): Product | undefined {
    return this.products.find((product) => product.id === id);
  }

  updateProduct(id: string, product: Partial<Product>): void {
    const index = this.products.findIndex((product) => product.id === id);
    if (index !== -1) {
      this.products[index] = { ...this.products[index], ...product };
      console.log("Produto atualizado:", this.products[index]);
    }
  }

  deleteProduct(id: string): void {
    this.products = this.products.filter((product) => product.id !== id);
    console.log("Produto deletado:", id);
  }

}
```
## Refatoração
Nesse contexto, a estratégia de refatoração que pode ser utilizada é a **Extract Superclass**, que refere-se a criação de uma única superclasse que mantém todas as propriedades e funcionalidades semelhantes. Com base nisso, o código exemplificado acima foi refatorado através da criação de uma superclasse abstrata denominada **DefaultEntity** e de uma superclasse genérica denominada **EntityDefaultService**.

* A classe abstrata **DefaultEntity** define as propriedades que todas as entidades do sistema devem ter, como o _id_ e os _timestamps_. 

```typescript
export abstract class DefaultEntity {
  id: string;
  createdAt: Date;
  updatedAt: Date;
  constructor() {
    this.id = Math.random().toString(36).substring(2);
    this.createdAt = new Date();
    this.updatedAt = new Date();
  }
}
```
* Com isso, as classes de entidades **Customer** e **Product** estendem a entidade **DefaultEntity**, herdando todas as suas propriedades. Dessa forma, o código das entidades se torna mais limpo e mais fácil de entender, tornando-o responsável apenas pela definição das propriedades específicas da entidade em questão.

```typescript
import { DefaultEntity } from "./default-entity";

export class Product extends DefaultEntity {
  name: string;
  price: number;
  stock: number;

  constructor(name: string, price: number) {
    super();
    this.name = name;
    this.price = price;
    this.stock = stock;
  }
}
```
```typescript
import { DefaultEntity } from "./default-entity";

export class Customer extends DefaultEntity {
  name: string;
  email: string;
  address: {
    street: string;
    number: number;
    complement: number;
  };

  constructor(name: string, email: string, address: object) {
    super();
    this.name = name;
    this.email = email;
    address: {
      street: this.address.street;
      number: this.address.number;
      complement: this.address.complement;
    }
  }
}
```
***
* A classe **EntityDefaultService** define um serviço (_service_) genérico, que oferece operações **CRUD** para uma coleção de itens do tipo **T**, que estende a classe **DefaultEntity**.

> O **T** é um **parâmetro genérico**. Ele representa um tipo genérico que será definido quando a classe **EntityDefaultService** for instanciada, garantindo que o serviço seja reutilizável para diferentes tipos de entidades, sem precisar duplicar código.
> O T é restrito a tipos que estendem a classe DefaultEntity (isto é indicado pela sintaxe T extends DefaultEntity), o que significa que qualquer tipo passado para T deve ter, no mínimo, a estrutura da DefaultEntity.

```typescript
import { DefaultEntity } from "../entities/default-entity";

export class EntityDefaultService<T extends DefaultEntity> {
  private items: T[] = [];

  create(item: T): void {
    this.items.push(item);
    console.log("Item criado:", item);
  }

  read(id: string): T | undefined {
    return this.items.find((item) => item.id === id);
  }

  update(id: string, updatedItem: Partial<T>): void {
    const index = this.items.findIndex((item) => item.id === id);
    if (index !== -1) {
      this.items[index] = { ...this.items[index], ...updatedItem };
      console.log("Item atualizado:", this.items[index]);
    }
  }

  delete(id: string): void {
    this.items = this.items.filter((item) => item.id !== id);
    console.log("Item deletado:", id);
  }
}
```
* As classes **CustomerService** e **ProductService** estendem a classe **EntityDefaultService** e herdam os métodos **CRUD** que ela implementa, permitindo que concentrem suas responsabilidades na implementação de funcionalidades específicas do seu contexto em questão. 

Essa abordagem, além de tornar o código mais limpo e mais fácil de entender ao diminuir sua complexidade, também o torna mais fácil de manter, menos custoso, e diminui o risco de falhas. Por exemplo, se houver alguma alteração na lógica de manipulação dos itens, isso pode ser feito diretamente na entidade **EntityDefaultService** e todas as classes que a estendem herdarão essas mudanças automaticamente.

```typescript
import { Customer } from "../entities/customer.entity";
import { EntityDefaultService } from "./entity-default-service";

export class CustomerService extends EntityDefaultService<Customer> {
    findByEmail(email: string): Customer | undefined {
    return this.items.find((customer) => customer.email === email);
  }
}

```
```typescript
import { Product } from "../entities/product.entity";
import { EntityDefaultService } from "./entity-default-service";

export class ProductService extends EntityDefaultService<Product> {
    isInStock(productId: string): boolean {
    const product = this.read(productId);
    return product ? product.stock > 0 : false;
  }
}
```

## Exemplo de Uso
* **Customer**
```typescript
const customerService = new CustomerService();

const customer1 = new Customer("1", "Alice", "alice@example.com");
customerService.create(customer1);

console.log(customerService.read("1"));

customerService.update("1", { name: "Alice Updated" });

console.log(customerService.findByEmail("alice@example.com"));

customerService.delete("1");
```
* **Product**
```typescript
const productService = new ProductService();

const product1 = new Product("1", "Laptop", 1500, 10);
productService.create(product1);

console.log(productService.read("1"));

productService.update("1", { price: 1400, stock: 8 });

console.log(productService.isInStock("1")); // true

console.log(productService.findByPriceRange(1000, 1600));

productService.delete("1");
```






