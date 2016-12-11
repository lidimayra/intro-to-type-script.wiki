### Task Runner

Um JavaScript task runner é uma forma de automatizar diversos processos em JS. Os mais populares são o _gulp_ e o _grunt_.

Seu uso dentro do curso é indicado para automatizar a tarefa de transformar o TypeScript em JavaScript (compilar o arquivo .ts para .js), entretanto, há outras possibilidades, como por exemplo, a concatenação de múltiplos arquivos JS, a minificação com o objetivo de reduzir o tamanho do script.


### Gulp
Para o curso, foi usado o _gulp_.

O gulp depende do node.js e pode ser instalado através do _npm_:
```
sudo npm install gulp -g
```

Após a instalação, é necessário acessar o arquivo `package.json` contido na pasta do projeto e inserir as seguintes dependências:

```node
  "devDependencies": {
    "gulp": "^3.8.10",
    "gulp-concat": "^2.4.3",
    "gulp-plumber": "^0.6.6",
    "gulp-typescript": "^2.4.0",
    "gulp-uglify": "^1.1.0"
  }
```

Temos acima 4 dependências: concat, plumber e uglify são usados apenas para manipular o JavaScript. Plumber is kind of an air catcher type thing. (???) Concat serve para concatenar múltiplos scripts e uglify remove espaços em branco de comentários e e minifica os scripts, ideal para fins de produção.

Feito isso, é possível realizar as instalações com uso do npm.
No terminal, dentro da pasta do projeto, basta digitar:

```
npm install
```

Este comando verifica o arquivo `package.json` e instala as dependências ali definidas.
Para configurar o gulp é necessário criar o arquivo `gulpfile.js`. As configurações iniciais
realizadas durante o curso podem ser conferidas [aqui](https://github.com/lidimayra/intro-to-type-script/commit/d11e595463a67ffd2abe4c261a64e08d8e702f43).

No arquivo de configuração foram definidos os paths dos arquivos de origem (ts) e dos arquivos compilados (js). Ao rodar o gulp, todo arquivo `.ts` salvo na pasta de origem será transformado para código js na pasta de destino.

Para rodar o gulp, basta utilizar o comando:
```
gulp
```