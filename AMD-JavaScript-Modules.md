Para criar um módulo AMD:
```
tsc --module amd myfile.ts
```

Para carregar o source do RequireJS, é necessário inserir o código abaixo na página principal da aplicação:
```html
<script data-main="scripts/helloAMDApp/main" src="scripts/require.js"></script>
```

O download do script pode ser feito no site do RequireJS.

O atributo `data-main` é um `data-attribute` HTML5. Um atributo customizado denominado `main`, este nome é reconhecido pelo RequireJS.

O valor inserido não é um arquivo .js. Deste ponto em diante, a extensão `.js` não será utilizada, apenas o nome do módulo.

Um exemplo simplificado do arquivo `main.ts`:
```typescript
require.config({
    baseUrl: 'scripts'
});
requirejs['init'];
```

O `require.js` insere um objeto `require` no escopo global, desta forma é possível chamar `require.config`.
`baseUrl` informa onde os módulos se encontram.

Neste caso, ao carregar o `data-main`, este `main` é visto como um módulo externo. Ao ser parseado, será possível localizar os demais módulos.

O que o `requirejs(['init'])` faz é rodar o módulo `init`, que por sua vez, aciona os outros.

Exemplo do arquivo `init.ts`
```typescript
// Importa o módulo helloAMD (que na realidade é um arquivo .ts) e associa um alias
// É similar a forma de importação de um módulo interno. A diferença é que neste caso, é
// o arquivo inteiro.
import myAMDModule = require('helloAMD');

// Agora myAMDModule passa a ser o módulo
(() => {
    var hello = new myAMDModule.Hello();
})();
```

Exemplo do arquivo `helloAMD.ts`
```typescript
export class Hello { ... }
export class World { ... }
```