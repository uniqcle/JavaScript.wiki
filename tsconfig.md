```js
{
  "compilerOptions": {
    /* Modules */
    "module": "commonjs",                                /* Specify what module code is generated. */
    "rootDir": "./src",                                  /* Specify the root folder within your source files. */
     "paths": {
      "@lib" : ["./lib/my-lib"]
     }, 

   /* Emit */
   "outDir": "./build",  
   "removeComments": true,

  }, 
  "files": [
    "app.ts"
  ], 

  //поддерживает паттерны
  "include": [
    "/**/app*"
  ], 

  //исключает
  "exclude": [
    "topics"
  ], 

  //путь до ts-конфига, который расширяет данный конфиг
  "extends": "./config.json"
}
```