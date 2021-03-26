### Babel 
```
//Init node project
npm init --yes

//install babel
npm i babel-cli@6.26.0 babel-core@6.26.0 babel-preset-env@1.6.1 --save-dev

//package.json заменяем
...
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1"
  },
...

//на следующее, предварительно создав папку build
  "scripts": {
    "babel": "babel --presets env index.js -o build/index.js"
  },

npm run babel
```
