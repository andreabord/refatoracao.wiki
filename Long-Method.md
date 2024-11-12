## O que é?

Quando um método tem um tamanho considerável e realiza várias operações, tornando difícil a leitura e a compreensão, a lógica do método é composta por diversos blocos, isso significa que o método faz mais do que uma única responsabilidade.

## Como ocorre?

O Long Method ocorre quando uma função ou método dentro do código se torna muito extenso e complexo, isso acontece quando um único método realiza múltiplas tarefas ou responsabilidades. 

## Qual é o problema?

O código se torna difícil de ler, com muitas linhas, ele se torna confuso para outros desenvolvedores, ou até para o autor original, entenderem o que o método faz em uma leitura rápida, perde-se a clareza, pois não é óbvio quais tarefas o método realiza, além disso, métodos extensos são um ambiente ideal para que códigos duplicados indesejados passem despercebidos. Quando um método trata de muitas tarefas ao mesmo tempo, qualquer modificação ou atualização em uma dessas tarefas se torna mais propensa a gerar bugs, já que pode interferir em outras partes do método que, a princípio, não deveriam ser afetadas.

## Exemplo Long Method:
O exemplo é Uma estrutura de áudio da Web para criar música interativa no navegador.
O método _getRealImaginary é responsável por calcular e retornar duas arrays (real e imag) que representam as partes de uma onda sonora com base em seu tipo e fase. O método contém várias condições e cálculos que se acumulam em uma lógica complexa.
[Confira aqui o código completo](https://github.com/Tonejs/Tone.js/blob/d44ff079dfd718a7b410baaab3acc8658e54a090/Tone/source/oscillator/Oscillator.ts#L4)

```TypeScript
private _getRealImaginary(
		type: ToneOscillatorType,
		phase: Radians
	): Float32Array[] {
		const fftSize = 4096;
		let periodicWaveSize = fftSize / 2;

		const real = new Float32Array(periodicWaveSize);
		const imag = new Float32Array(periodicWaveSize);

		let partialCount = 1;
		if (type === "custom") {
			partialCount = this._partials.length + 1;
			this._partialCount = this._partials.length;
			periodicWaveSize = partialCount;
			// if the partial count is 0, don't bother doing any computation
			if (this._partials.length === 0) {
				return [real, imag];
			}
		} else {
			const partial = /^(sine|triangle|square|sawtooth)(\d+)$/.exec(type);
			if (partial) {
				partialCount = parseInt(partial[2], 10) + 1;
				this._partialCount = parseInt(partial[2], 10);
				type = partial[1] as ToneOscillatorType;
				partialCount = Math.max(partialCount, 2);
				periodicWaveSize = partialCount;
			} else {
				this._partialCount = 0;
			}
			this._partials = [];
		}

		for (let n = 1; n < periodicWaveSize; ++n) {
			const piFactor = 2 / (n * Math.PI);
			let b;
			switch (type) {
				case "sine":
					b = n <= partialCount ? 1 : 0;
					this._partials[n - 1] = b;
					break;
				case "square":
					b = n & 1 ? 2 * piFactor : 0;
					this._partials[n - 1] = b;
					break;
				case "sawtooth":
					b = piFactor * (n & 1 ? 1 : -1);
					this._partials[n - 1] = b;
					break;
				case "triangle":
					if (n & 1) {
						b =
							2 *
							(piFactor * piFactor) *
							(((n - 1) >> 1) & 1 ? -1 : 1);
					} else {
						b = 0;
					}
					this._partials[n - 1] = b;
					break;
				case "custom":
					b = this._partials[n - 1];
					break;
				default:
					throw new TypeError("Oscillator: invalid type: " + type);
			}
			if (b !== 0) {
				real[n] = -b * Math.sin(phase * n);
				imag[n] = b * Math.cos(phase * n);
			} else {
				real[n] = 0;
				imag[n] = 0;
			}
		}
		return [real, imag];
}
```
## Refatoração:
Para refatorar o método _getRealImaginary, foi usada a estratégia de [Extract Method](https://refactoring.guru/extract-method), essa abordagem consiste em dividir um método longo em métodos menores, cada um responsável por uma parte específica da lógica, isso melhora a legibilidade e a manutenção do código.
Método principal simplificado, o método _getRealImaginary agora possui uma lógica mais clara, focando em controlar o fluxo de execução, enquanto a lógica específica é delegada para métodos auxiliares. O método _calculatePartialCount é responsável por determinar quantos "partials" devem ser calculados, com lógica clara e específica para os diferentes tipos de osciladores, ele retorna o número de parciais necessários e mantém a responsabilidade de calcular o tamanho da onda. O método _calculateRealImaginaryValues lida com a lógica para calcular os valores reais e imaginários com base no tipo de oscilador, mantendo o cálculo organizado. Essas soluções de refatoramento tem benefícios como facilitar a  legibilidade, manutenção e testes, ajudando a manter o código com as melhores práticas de desenvolvimento, melhorando sua qualidade geral.

```TypeScript
private _getRealImaginary(type: ToneOscillatorType, phase: Radians): Float32Array[] {
    const fftSize = 4096;
    let periodicWaveSize = fftSize / 2;

    const real = new Float32Array(periodicWaveSize);
    const imag = new Float32Array(periodicWaveSize);

    let partialCount = this._calculatePartialCount(type);
    periodicWaveSize = Math.max(partialCount, 2);
    
    for (let n = 1; n < periodicWaveSize; ++n) {
        const { real: realValue, imag: imagValue } = this._calculateRealImaginaryValues(type, phase, n, partialCount);
        real[n] = realValue;
        imag[n] = imagValue;
    }
    
    return [real, imag];
}

private _calculatePartialCount(type: ToneOscillatorType): number {
    if (type === "custom") {
        if (this._partials.length === 0) {
            return 1; // Return default count if no partials are present
        }
        this._partialCount = this._partials.length;
        return this._partialCount + 1;
    } else {
        const partial = /^(sine|triangle|square|sawtooth)(\d+)$/.exec(type);
        if (partial) {
            this._partialCount = parseInt(partial[2], 10);
            return this._partialCount + 1;
        }
        this._partialCount = 0;
        return 1; // Default count for other types
    }
}

private _calculateRealImaginaryValues(type: ToneOscillatorType, phase: Radians, n: number, partialCount: number): { real: number, imag: number } {
    const piFactor = 2 / (n * Math.PI);
    let b: number;

    switch (type) {
        case "sine":
            b = n <= partialCount ? 1 : 0;
            break;
        case "square":
            b = n & 1 ? 2 * piFactor : 0;
            break;
        case "sawtooth":
            b = piFactor * (n & 1 ? 1 : -1);
            break;
        case "triangle":
            b = n & 1 ? 2 * (piFactor * piFactor) * (((n - 1) >> 1) & 1 ? -1 : 1) : 0;
            break;
        case "custom":
            b = this._partials[n - 1];
            break;
        default:
            throw new TypeError("Oscillator: invalid type: " + type);
    }

    return {
        real: b !== 0 ? -b * Math.sin(phase * n) : 0,
        imag: b !== 0 ? b * Math.cos(phase * n) : 0,
    };
}

```


