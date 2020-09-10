# asycn/awati
[asycn/awat 使用说明](https://github.com/Mirror198829/promise)
# 【字符串】补白
`str.padStart(targetLength [, padString])`  
`str.padEnd(targetLength [, padString])`
#### 示例
``` javascript
'es8'.padStart(6, 'woof');  // 'wooes8'
'es8'.padStart(14, 'wow');  // 'wowwowwowwoes8'
'es8'.padStart(7, '0');     // '0000es8'

'es8'.padEnd(2);          // 'es8' '
'es8'.padEnd(6, 'woof');  // 'es8woo'
'es8'.padEnd(14, 'wow');  // 'es8wowwowwowwo'
```
# Object.getOwnPropertyDescriptors
获取【Object】描述符
``` javascript
let datas = {Lilei:90,Wang:67,Zhang:50}
Object.defineProperty(datas,'Zhang',{enumerable:false})
console.log(Object.keys(datas)) //(2) ["Lilei", "Wang"]
console.log(Object.getOwnPropertyDescriptors(datas)) 
//Lilei: {value: 90, writable: true, enumerable: true, configurable: true}
//Wang: {value: 67, writable: true, enumerable: true, configurable: true}
//Zhang: {value: 50, writable: true, enumerable: false, configurable: true}
```