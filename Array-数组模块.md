## isArrEmpty(arr)
判断数组是否为空
### 参数
* {Array} arr
### 返回
* {Boolean}

## isArrEqual(arrA, arrB)
判断两个数组内容（非地址）是否相同
### 参数
* {Array} arrA
* {Array} arrB
### 返回
* {Boolean}

## cloneArr(arr)
深度复制数组
### 参数
* {Array} arr
### 返回
* {Array}

## countArrItem(arr, item)
数组元素计数
### 参数
* {Array} arr
* {Mixed} item
### 返回
* {Number}

## addArrUniqItem(arr, items)
数组添加唯一元素
### 参数
* {Array} arr
* {Array | Mixed} items
### 返回
* {Array}

## removeArrItem(arr, items)
数组移除元素
### 参数
* {Array} arr
* {Array | Mixed} items
### 返回
* {Array}

## toggleArrItem(arr, items)
数组切换元素
### 参数
* {Array} arr
* {Array | Mixed} items
### 返回
* {Array}

## getArrFisrtItem(arr, num = 1)
获取数组第一个（几个）元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}

## getArrLastItem(arr, num = 1)
获取数组最后一个（几个）元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}

## getArrGreatestItem(arr, num = 1)
获取数组最大的（几个）元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}

## getArrLeastItem(arr, num = 1)
获取数组最小的（几个）元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}

## getArrGreatestItemBy(arr, num = 1)
根据元素属性，获取数组最大的（几个）元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}

## getArrLeastItemBy(arr, num = 1)
根据元素属性，获取数组最小的（几个）元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}

## getArrRepeatedItem(arr, times?)
获取数组重复元素
### 参数
* {Array} arr
* {Number | Function} times
### 返回
* {Array}

## uniqArr(arr)
数组元素去重
### 参数
* {Array} arr
### 返回
* {Array}

## unionArr(...arrs)
数组并集
### 参数
* {[Array]} arrs
### 返回
* {Array}

## intersectArr(...arrs)
数组交集
### 参数
* {[Array]} arrs
### 返回
* {Array}

## sortArr（arr, order = 'asc')
数组排序
### 参数
* {Array} arr
* {String} order
### 返回
* {Array}

## sortArrBy（arr, field, order = 'asc')
数组根据元素属性排序
### 参数
* {Array} arr
* {String} field
* {String} order
### 返回
* {Array}

## shuffleArr(arr)
数组随机排序
### 参数
* {Array} arr
### 返回
* {Array}

## getArrSample(arr, num = 1)
随机获取数组元素
### 参数
* {Array} arr
* {Number} num
### 返回
* {Array | Mixed}