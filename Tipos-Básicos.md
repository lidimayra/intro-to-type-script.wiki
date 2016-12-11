## Tipos básicos

Considere o código abaixo:
```javascript
function total (x, y) {
    return ( x + Y );
}

total('1', 2);
```

Ao chamar a função `total()`, o primeiro parâmetro foi passado como uma string. Isto faria com que o resultado retornado fosse `12`, um resultado que tende a ser diferente do desejado.

O que o TypeScript faz é fornecer suporte a tipos básicos.

Como é feita esta declaração?

```javascript
// Pseudocódigo
var nomeDaVariavel: TipoTypeScript = value;

// Código TypeScript
var age: number = 5;
var name: string = 'Anders';
var isLoaded: boolean = false;
var pets: string[] = ['Fido', 'Lassie', 'Rover'];
```