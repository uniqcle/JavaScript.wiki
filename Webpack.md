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

<details>
<summary> Настройка babel. Babel polyfill </summary>

```
npm i babel-loader @babel/core @babel/preset-env -D // --save-dev
```

> правки ```webpack.config.js```

```js
module: {
        rules: [
            {
                test: /\.(?:js|mjs|cjs)$/,
                exclude: /node_modules/,
                use: {
                    loader: 'babel-loader',
                    options: {
                        presets: [
                            ['@babel/preset-env']
                        ],
                    }
                }
            }
        ]
    }
```

> создаем файл с настройками ```.babelrc```

```js
{
    "presets" : [
       [
        "@babel/env", 
        {
            "useBuiltIns": "usage", 
            "corejs" : "3", 
            "targets" : {
                "browsers" : [
                    "last 5 versions", 
                    "ie >= 8"
                ]
            }
        }
       ]
    ]
}
```

> далее ```npm run dev```

Далее добавляем поддержку полифилом

Устанавливаем ```npm i @babel/polyfill -S```

Подсключаем в главный файл ```main.js```, в самом верху, 
с которого начинаем сборку нашего проекта

```js
require("@babel/polyfill");
...
```

для того чтобы полифилл загружался по умолчанию во всех файлах в ```webpack.config.js```

```js
module.exports = {
    //entry: './src/js/main.js',
    entry: {
        babelpolyfill: '@babel/polyfill',
        index: './src/js/main.js'
    },

    output: {
        path: path.resolve(__dirname, 'dist'),
        filename: 'js/[name].bundle.js'
    },
```

```html
...
<script defer="defer" src="js/babelpolyfill.bundle.js?60a9735c2a512b69f8dc"></script>
<script defer="defer" src="js/index.bundle.js?60a9735c2a512b69f8dc"></script>
```

</details>