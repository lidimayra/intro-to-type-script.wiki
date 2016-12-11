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

Os tipos podem ser associados às variáveis através de anotações explícitas como:
```javascript
var x: number;
```

Ou através de inferência de tipos implícita como:
```javascript
var x = 1;
```

Que infere o tipo de `x` ao tipo primitivo `Number`, dado que este é o tipo do valor utilizado para inicializar `x`.

### Tipo Any e tipos primitivos
Todos os tipos em TypeScript são subtipos de um tipo chamado Any. A palavra-chave `any` referencia este tipo. O tipo Any é o único que pode representar qualquer valor JS sem restrições.

Os tipos primitivos são **Number**, **Boolean**, **String**, **Void**, **Null** e **Undefined** juntos aos tipos enum definidos pelo usuário. A finalidade de Void é indicar a ausência de um valor, como uma função sem retorno. Não é possível referenciar explicitamente os tipos Null e Undefined - apenas valores desses tipos podem ser referenciados, usando as definições literais.

### Tipos Void e Null
O tipo Void, referenciado pela palavra-chave `void`, representa a ausência de um valor e é usado como o tipo de retorno de funções sem retorno.

Os únicos valores possíveis para o tipo Void são `null` e `undefined`. O tipo Void é um subtipo do tipo Any e é um supertipo do tipos Null e Undefined.

O literal `null` referencia o único valor do tipo Null. Não é possível referenciar diretamente o tipo Null.

O Null é um subtipo de todos os tipos, exceto o tipo Undefined. Isso significa que `null` é considerado um valor válido para todos os tipos primitivos, object types e type parameters, inclusive os tipos Number e Boolean.

Exemplos:
```javascript
var n: number = null;   // Primitives can be null
var x = null;           // Same as x: any = null
var e: Null;            // Error, can't reference Null type
```