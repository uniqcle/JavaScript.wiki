* Synchronous requests AJAX
  - Method ```GET```
  - Method ```POST```

### Synchronous
Если в методе ```open``` третий параметр ```async``` установлен на ```false```, запрос выполняется синхронно.

Другими словами, выполнение JavaScript останавливается на ```send()``` и возобновляется после получения ответа. 