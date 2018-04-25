## chain(input, func, [func, param]?)
(伪)链式操作，支持库函数及自定义函数
### Params
* {Mixed} input
* {String | Function} func
* {Mixed} param
### Return
* {Mixed}
### Example
``` js
xd.chain('test', 'funcA', ['funcB', 'param'], customFuncA, [customFuncB, 'param'])
```