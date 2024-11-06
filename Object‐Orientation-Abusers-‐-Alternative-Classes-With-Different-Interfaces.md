## O que é?
O code smell conhecido como **Alternative Classes with Different Interfaces** é um problema de codificação que se refere a implementação de métodos ou propriedades semelhantes ou idênticas em duas ou mais classes alternativas. 

## Como ocorre?

Ocorre quando duas ou mais classes possuem métodos e propriedades semelhantes ou idênticas, mas com nomes diferentes.


## Qual é o problema?
O problema resulta em duplicação de código e também dificulta o entendimento, a manutenção e a extensibilidade do projeto.

## Exemplo:

Os trechos de código abaixo representam duas classes (**Carro** e **Caminhão**) que implementam propriedades similares e métodos que realizam funções idênticas, porém com nomes diferentes. Tais métodos e propriedades são:

* Métodos em comum:
> * “_**ligarMotor()**_” e “**_ligar()_**” - ambos responsáveis por ligar o motor do veículo. 
> * “**_desligarMotor()_**” e “_**desligar()**_” - ambos responsáveis por desligar o motor do veículo.
> * “_**mover()**_” e “_**dirigir()**_” - ambos responsáveis por mover o veículo em questão. 
> * “**_abastecerTanque()_**” e “**_abastecer()_**” - ambos responsáveis por abastecer o tanque. 

* Propriedades em comum:
> *  “**_consumoDeCombustivel_**” e “**_consumoPorKm_**”- armazena o consumo de combustível por km do veículo.
> *  “_**capacidadeDoTanque**_” e “_**tamanhoDoTanque**_” - armazena a capacidade do tanque de combustível do veículo.
> *  “**_nivelDeCombustivelAtual_**” e “_**nivelDeCombustivel**_” - armazena o nível atual de combustível do veículo.
> *  “_**motorLigado**_” - armazena valores booleanos. 

```typescript

class Caminhao {
  private consumoPorKm: number;
  private tamanhoDoTanque: number;
  private nivelDeCombustivel: number;
  private capacidadeDeCarga: number;
  private quantidadeDeCarga: number;
  private motorLigado: boolean;

  constructor(
    consumoPorKm: number,
    tamanhoDoTanque: number,
    capacidadeDeCarga: number
  ) {
    this.consumoPorKm = consumoPorKm;
    this.tamanhoDoTanque = tamanhoDoTanque;
    this.nivelDeCombustivel = tamanhoDoTanque;
    this.capacidadeDeCarga = capacidadeDeCarga;
    this.quantidadeDeCarga = 0;
    this.motorLigado = false;
  }

  ligar(): void {
    this.motorLigado = true;
    console.log("Motor ligado.");
  }

  desligar(): void {
    this.motorLigado = false;
    console.log("Motor desligado.");
  }

  dirigir(): void {
    if (this.motorLigado) {
      if (this.nivelDeCombustivel > 0) {
        this.nivelDeCombustivel -= this.consumoPorKm / 100;
        console.log("Veículo em movimento.");
      } else {
        console.log("Combustível insuficiente para mover.");
      }
    } else {
      console.log("Ligue o motor primeiro!");
    }
  }

  abastecer(quantidade: number): void {
    if (this.nivelDeCombustivel + quantidade <= this.tamanhoDoTanque) {
      this.nivelDeCombustivel += quantidade;
      console.log(
        `Abastecido com ${quantidade} litros. Nível atual de combustível: ${this.nivelDeCombustivel}`
      );
    } else {
      console.log("Não é possível abastecer além da capacidade do tanque.");
    }
  }

  carregar(peso: number): void {
    if (peso + this.quantidadeDeCarga <= this.capacidadeDeCarga) {
      this.quantidadeDeCarga += peso;
      console.log(`Carregando ${peso}kg de carga.`);
    } else {
      console.log("Carga excede a capacidade!");
    }
  }

  descarregar(peso: number): void {
    if (peso <= this.quantidadeDeCarga) {
      this.quantidadeDeCarga -= peso;
      console.log(`Descarregando ${peso}kg de carga.`);
    } else {
      console.log("Carga insuficiente para descarregar!");
    }
  }
}
```

```typescript
class Carro {
  private consumoDeCombustivel: number; // L/100km
  private capacidadeDoTanque: number; // Litros
  private nivelDeCombustivelAtual: number;
  private temBancoTraseiro: boolean;
  private temTetoSolar: boolean;
  private motorLigado: boolean;

  constructor(
    consumoDeCombustivel: number,
    capacidadeDoTanque: number,
    temBancoTraseiro: boolean,
    temTetoSolar: boolean
  ) {
    this.consumoDeCombustivel = consumoDeCombustivel;
    this.capacidadeDoTanque = capacidadeDoTanque;
    this.nivelDeCombustivelAtual = capacidadeDoTanque; // Tanque cheio
    this.temBancoTraseiro = temBancoTraseiro;
    this.temTetoSolar = temTetoSolar;
    this.motorLigado = false;
  }

  ligarMotor(): void {
    this.motorLigado = true;
    console.log("Motor ligado.");
  }

  desligarMotor(): void {
    this.motorLigado = false;
    console.log("Motor desligado.");
  }

  moverParaFrente(): void {
    if (this.motorLigado) {
      if (this.nivelDeCombustivelAtual > 0) {
        this.nivelDeCombustivelAtual -= this.consumoDeCombustivel / 100;
        console.log("Veículo em movimento.");
      } else {
        console.log("Combustível insuficiente para mover.");
      }
    } else {
      console.log("Ligue o motor primeiro!");
    }
  }

  abastecerTanque(quantidade: number): void {
    if (this.nivelDeCombustivelAtual + quantidade <= this.capacidadeDoTanque) {
      this.nivelDeCombustivelAtual += quantidade;
      console.log(
        `Abastecido com ${quantidade} litros. Nível atual de combustível: ${this.nivelDeCombustivelAtual}`
      );
    } else {
      console.log("Não é possível abastecer além da capacidade do tanque.");
    }
  }

  abrirTetoSolar(): void {
    if (!this.temTetoSolar) {
      console.log("O carro não tem teto solar.");
      return;
    } else {
      console.log("Teto solar aberto.");
    }
  }

  deitarBancosTraseiros(): void {
    if (!this.temBancoTraseiro) {
      console.log("O carro não tem bancos traseiros.");
      return;
    } else {
      console.log("Bancos traseiros dobrados.");
    }
  }
}


```
## Como resolver?
A estratégia de refatoração que pode ser utilizada para resolver o problema é a [Extract Superclass](https://refactoring.guru/extract-superclass), que refere-se a criação de uma classe abstrata, a qual atua como uma superclasse ao implementar as propriedades e os métodos comuns entre classes subjacentes.

Os exemplos de código abaixo demonstram a resolução do problema através da criação de uma classe abstrata denominada **Veículo**. Tanto a classe **Carro** quanto a classe **Caminhão** estendem a superclasse **Veículo**, herdando os métodos e propriedades em comuns.


```typescript
export abstract class Veiculo {
  protected consumoCombustivel: number;
  protected capacidadeTanque: number;
  private motorLigado: boolean;
  private nivelCombustivelAtual: number;

  constructor(consumoCombustivel: number, capacidadeTanque: number) {
    this.consumoCombustivel = consumoCombustivel;
    this.capacidadeTanque = capacidadeTanque;
    this.motorLigado = false;
    this.nivelCombustivelAtual = capacidadeTanque;
  }

  ligar(): void {
    this.motorLigado = true;
    console.log("Motor ligado.");
  }

  desligar(): void {
    this.motorLigado = false;
    console.log("Motor desligado.");
  }

  mover(): void {
    if (this.motorLigado) {
      if (this.nivelCombustivelAtual >= this.consumoCombustivel / 100) {
        this.nivelCombustivelAtual -= this.consumoCombustivel / 100;
        console.log(
          `Veículo em movimento. Combustível restante: ${this.nivelCombustivelAtual} litros.`
        );
      } else {
        console.log("Combustível insuficiente para mover.");
      }
    } else {
      console.log("Ligue o motor primeiro!");
    }
  }

  abastecer(quantidade: number): void {
    if (this.nivelCombustivelAtual + quantidade <= this.capacidadeTanque) {
      this.nivelCombustivelAtual += quantidade;
      console.log(
        `Reabastecido com ${quantidade} litros. Nível atual de combustível: ${this.nivelCombustivelAtual}`
      );
    } else {
      console.log("Não é possível abastecer além da capacidade do tanque.");
    }
  }
}

```

```typescript
import { Veiculo } from "./vehicle";

export class Caminhao extends Veiculo {
  private capacidadeCarga: number;
  private quantidadeCarga: number;

  constructor(
    consumoPorKm: number,
    tamanhoTanque: number,
    capacidadeCarga: number
  ) {
    super(consumoPorKm, tamanhoTanque);
    this.capacidadeCarga = capacidadeCarga;
    this.quantidadeCarga = 0;
  }

  carregar(peso: number): void {
    if (peso + this.quantidadeCarga <= this.capacidadeCarga) {
      this.quantidadeCarga += peso;
      console.log(`Carregando ${peso}kg de carga.`);
    } else {
      console.log("Carga excede a capacidade!");
    }
  }

  descarregar(peso: number): void {
    if (peso <= this.quantidadeCarga) {
      this.quantidadeCarga -= peso;
      console.log(`Descarregando ${peso}kg de carga.`);
    } else {
      console.log("Não há carga suficiente para descarregar!");
    }
  }
}


```

```typescript
import { Veiculo } from "./vehicle";

export class Carro extends Veiculo {
  private temBancoTraseiro: boolean;
  private temTetoSolar: boolean;

  constructor(
    consumoDeCombustivel: number,
    capacidadeDoTanque: number,
    temBancoTraseiro: boolean,
    temTetoSolar: boolean
  ) {
    super(consumoDeCombustivel, capacidadeDoTanque);
    this.temBancoTraseiro = temBancoTraseiro;
    this.temTetoSolar = temTetoSolar;
  }

  abrirTetoSolar(): void {
    if (!this.temTetoSolar) {
      console.log("O carro não tem teto solar.");
      return;
    } else {
      console.log("Teto solar aberto.");
    }
  }

  deitarBancosTraseiros(): void {
    if (!this.temBancoTraseiro) {
      console.log("O carro não tem bancos traseiros.");
      return;
    } else {
      console.log("Bancos traseiros dobrados.");
    }
  }
}

```

Assim, além de eliminar a duplicação de código, essa estratégia de refatoração torna as classes mais limpas e coesas, possibilitando que elas agrupem apenas funcionalidades específicas associadas ao seu contexto.


