## chain(input, func, [func, param]?)
(伪)链式操作，支持库函数及自定义函数
### params
* {Mixed} input
* {String | Function} func
* {Mixed} param
### return
* {Mixed}
### example
``` js
xd.chain('test', 'funcA', ['funcB', 'param'], customFuncA, [customFuncB, 'param'])
```