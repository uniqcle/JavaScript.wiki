<details>
<summary> init webpack </summary>

```
npm init                               // npm init --yes инициализируем проект
npm i webpack webpack-cli --save-dev   // устанавливаем зависимости
```

> ```webpack.config.js```  создаем конф. файл 

```js
const path = require('path')

module.exports = {
    entry: './src/js/main.js',
    output: {
        path: path.resolve(__dirname, 'dist/js'),
        filename: 'bundle.js'
    },
    //mode: 'development'
}
```

> package.json

```
...
  "scripts": {
    "dev": "webpack --mode development", 
    "build": "webpack --mode production"
  },
...
```

> ```npm run dev``` / ```npm run build```

</details>


<details>
<summary> Установка webpack-dev-server </summary>

```webpack-dev-server```

Режим разработки с реальным обновлением страницы

```npm i webpack-dev-server --save-dev```

> правим конфигурационный файл ```webpack.config.js```

```js
const path = require('path')

module.exports = {
    entry: './src/js/main.js',
    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'js/bundle.js'
    },
    //mode: 'development'

    devServer: {
        static: {
            directory: path.join(__dirname, "./dist"),
        },
    },
}
```

Описываем запуск ```package.json```

```js
...
"scripts": {
    "dev": "webpack --mode development",
    "build": "webpack --mode production", 
    // при данном режиме файл bundle.js не создается. 
    // А создается виртуально. 
    "start": "webpack-dev-server --mode development --open"  
  },
...
```

далее 

```npm run start```

</details>

<details>
<summary> Установка html-webpack-plugin </summary>

```html-webpack-plugin```

```npm i html-webpack-plugin --save-dev```

> правим конфигурационный файл ```webpack.config.js```

```js
const path = require('path')
const HtmlWebpackPlugin = require('html-webpack-plugin')

module.exports = {
    entry: './src/js/main.js',
    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'js/bundle.js'
    },
    //mode: 'development'

    devServer: {
        static: {
            directory: path.join(__dirname, "./dist"),
        },
    },

    plugins: [
        new HtmlWebpackPlugin({
            filename: 'index.html',
            template: './src/index.html',
            title: 'New title',
            hash: true,
        })
    ]
}
```

```npm run start``` или ```npm run dev```

</details>