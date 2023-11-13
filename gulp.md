Описание базовых пакетов:

```gulp``` — собственно Gulp

```gulp-sass``` — Сборка SASS / SCSS

```sass``` — Необходим для сборки SASS / SCSS

```gulp-file-include``` — Подключение файлов друг в друга. HTML include

```gulp-clean``` — Удаление файлов

```gulp-server-livereload``` — Сервер с автообновлением страницы

```gulp-sourcemaps``` — Исходные карты для CSS

```gulp-plumber``` — Фикс ошибок при сборке

```gulp-notify``` — Нотификации

```gulp-group-css-media-queries``` — Группировка CSS медиа запросов

```webpack-stream style-loader css-loader``` — сборка JS

```gulp-babel @babel/core @babel/preset-env``` — babel для JS

```gulp-imagemin@7``` — сжатие изображений

```gulp-changed``` — отслеживание изменений в файла

```gulp-webp gulp-webp-html gulp-webp-css``` — работа с webp


```
npm i gulp  gulp-sass sass gulp-file-include gulp-clean gulp-server-livereload gulp-sourcemaps 
gulp-plumber gulp-notify gulp-group-css-media-queries  --save-dev
```

install gulp command line interface
```
npm install --global gulp-cli
```

```js
const gulp = require('gulp');

gulp.task('hello', function (done) {
    console.log('Hello from Gulp')
    done();
});

gulp.task('default', gulp.series('hello'))
```