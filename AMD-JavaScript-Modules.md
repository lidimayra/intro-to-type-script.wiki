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