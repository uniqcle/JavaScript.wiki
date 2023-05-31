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

<details>
<summary>example webpack config </summary>

```js
const path = require('path')
const HTMLWebpackPlugin = require('html-webpack-plugin')      // работа с html
const {CleanWebpackPlugin} = require('clean-webpack-plugin') //очистка старых бандлов
const CopyWebpackPlugin = require('copy-webpack-plugin')
const MiniCssExtractPlugin = require('mini-css-extract-plugin')
const OptimizeCssAssetWebpackPlugin = require('optimize-css-assets-webpack-plugin')
const TerserWebpackPlugin = require('terser-webpack-plugin')
const {BundleAnalyzerPlugin} = require('webpack-bundle-analyzer')

const isDev = process.env.NODE_ENV === 'development'
const isProd = !isDev

const optimization = () => {
  const config = {
    splitChunks: {
      chunks: 'all'
    }
  }

  if (isProd) {
    config.minimizer = [
      new OptimizeCssAssetWebpackPlugin(),
      new TerserWebpackPlugin()
    ]
  }

  return config
}

const filename = ext => isDev ? `[name].${ext}` : `[name].[hash].${ext}`

const cssLoaders = extra => {
  const loaders = [
    {
      loader: MiniCssExtractPlugin.loader,
      options: {
        hmr: isDev,
        reloadAll: true
      },
    },
    'css-loader'
  ]

  if (extra) {
    loaders.push(extra)
  }

  return loaders
}

const babelOptions = preset => {
  const opts = {
    presets: [
      '@babel/preset-env'
    ],
    plugins: [
      '@babel/plugin-proposal-class-properties'
    ]
  }

  if (preset) {
    opts.presets.push(preset)
  }

  return opts
}


const jsLoaders = () => {
  const loaders = [{
    loader: 'babel-loader',
    options: babelOptions()
  }]

  if (isDev) {
    loaders.push('eslint-loader')
  }

  return loaders
}

const plugins = () => {
  const base = [
    new HTMLWebpackPlugin({
      template: './index.html',
      minify: {
        collapseWhitespace: isProd
      }
    }),
    new CleanWebpackPlugin(),
    new CopyWebpackPlugin({
      patterns: [
        {
          from: path.resolve(__dirname, 'src/favicon.ico'),
          to: path.resolve(__dirname, 'dist')
        }
      ]
    }),
    new MiniCssExtractPlugin({
      filename: filename('css')
    })
  ]

  if (isProd) {
    base.push(new BundleAnalyzerPlugin())
  }

  return base
}

module.exports = {
  context: path.resolve(__dirname, 'src'),
  mode: 'development',
  entry: {
    main: ['@babel/polyfill', './index.jsx'],
    analytics: './analytics.ts'
  },
  output: {
    filename: filename('js'),
    path: path.resolve(__dirname, 'dist')
  },
  resolve: {
    extensions: ['.js', '.json', '.png'],
    alias: {
      '@models': path.resolve(__dirname, 'src/models'),
      '@': path.resolve(__dirname, 'src'),
    }
  },
  optimization: optimization(),
  devServer: {
    port: 4200,
    hot: isDev
  },
  devtool: isDev ? 'source-map' : '',
  plugins: plugins(),
  module: {
    rules: [
      {
        test: /\.css$/,
        use: cssLoaders()
      },
      {
        test: /\.less$/,
        use: cssLoaders('less-loader')
      },
      {
        test: /\.s[ac]ss$/,
        use: cssLoaders('sass-loader')
      },
      {
        test: /\.(png|jpg|svg|gif)$/,
        use: ['file-loader']
      },
      {
        test: /\.(ttf|woff|woff2|eot)$/,
        use: ['file-loader']
      },
      {
        test: /\.xml$/,
        use: ['xml-loader']
      },
      {
        test: /\.csv$/,
        use: ['csv-loader']
      },
      {
        test: /\.js$/,
        exclude: /node_modules/,
        use: jsLoaders()
      },
      {
        test: /\.ts$/,
        exclude: /node_modules/,
        loader: {
          loader: 'babel-loader',
          options: babelOptions('@babel/preset-typescript')
        }
      },
      {
        test: /\.jsx$/,
        exclude: /node_modules/,
        loader: {
          loader: 'babel-loader',
          options: babelOptions('@babel/preset-react')
        }
      }
    ]
  }
}
```

</details>