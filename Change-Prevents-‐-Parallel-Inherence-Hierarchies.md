## O que é?

O code smell **Parallel Inheritance Hierarchies**, em português Hierarquia de Heranças Paralela, é um problema de codificação que se manifesta quando, ao criar uma subclasse de uma hierarquia, também é necessário criar uma subclasse correspondente a outra hierarquia. resultando em  complexidade e duplicação de código, especialmente à medida que o sistema cresc


## Qual é o problema?

Pode tornar o código mais difícil de ler, modificar e expandir, pois:

* Pode resultar em complexidade e duplicação de código, especialmente à medida que o sistema cresce.
* Exige que cada nova classe em uma hierarquia tenha uma correspondente na outra, aumentando o trabalho de manutenção.
* Eleva o risco de erros e inconsistências, já que alterações precisam ser sincronizadas manualmente entre hierarquias, aumentando a chance de os desenvolvedores esquecerem de modificar uma hierarquia ao adicionar ou atualizar algo na outra. 

## Exemplo: 
Os blocos de código abaixo representam duas hierarquias de classes paralelas: _**Product**_ e _**Tax**_. Para cada subclasse de _Product_ (como _**Electronics**_ e _**Clothing**_), existe uma subclasse correspondente em _Tax_ (_**ElectronicsTax**_ e _**ClothingTax**_), criando uma uma hierarquia paralela onde, sempre que um novo tipo de _product_ é criado, se torna necessário criar uma classe correspondente de _tax_. Assim, se for necessário adicionar um novo tipo de _product_, como **_Furniture_**, é preciso criar uma classe correspondente, como _**FurnitureTax**_, mantendo a hierarquia paralela.

* Hierarquia de Products:

```typescript
export abstract class Product {
    abstract getPrice(): number;
    abstract getTax(): Tax;
}
```

```typescript
class Electronics extends Product {
    getPrice(): number {
        return 1000;
    }
    getTax(): Tax {
        return new ElectronicsTax();
    }
}
```
```typescript
class Clothing extends Product {
    getPrice(): number {
        return 50;
    }
    getTax(): Tax {
        return new ClothingTax();
    }
}
```

***
* Hierarquia de Tax:

```typescript
export abstract class Tax {
    abstract calculateTax(price: number): number;
}
```

```typescript
class ElectronicsTax extends Tax {
    calculateTax(price: number): number {
        return price * 0.2;
    }
}
```

```typescript
class ClothingTax extends Tax {
    calculateTax(price: number): number {
        return price * 0.1; 
    }
}
```
## Refatoração

Para solucionar este problema utilizou-se a estratégia de refatoração **Move Method** e **Move Field**, movendo o método _**calculateTax**_ para a classe **_Product_**, onde ele pode ser implementado de forma personalizada conforme necessário para cada tipo de produto. Com isso, foi possível remover a classe **_Tax_** e eliminar sua hieraquia.  

```typescript
export abstract class Product {
    abstract getPrice(): number;
    abstract calculateTax(): number;
}
```

```typescript
class Electronics extends Product {
    getPrice(): number {
        return 1000;
    }

    calculateTax(): number {
        return this.getPrice() * 0.2; 
    }
}
```

```typescript
class Clothing extends Product {
    getPrice(): number {
        return 50;
    }

    calculateTax(): number {
        return this.getPrice() * 0.1; 
    }
}
```
