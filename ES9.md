# for await of
``` javascript
function Gen(time) {
   return new Promise((resolve, reject) => {
	setTimeout(() => {
		resolve(time)
	}, time)
   })
}
async function test() {
  let arr = [Gen(1000), Gen(2000), Gen(5000)]
  for await (let item of arr) {
	console.log(Date.now(), item)
  }
}
test()
```
# Promise.prototype.finally()
promise的兜底操作，无论是resolve还是reject，都会走到这个方法
``` javascript
function Gen(time) {
    return new Promise((resolve, reject) => {
        setTimeout(() => {
            if (time < 500) {
                resolve(time)
            } else {
                reject(time)
            }
        }, time)
    })
}
Gen(Math.random()*1000)
    .then(val => console.log('resolve',val))
    .catch(err => console.log('err',err))
    .finally(()=>{console.log('finnish')})
```
# 【object】 spread/扩展 rest/拆分
> spread
``` javascript
let obj1 = {
    a:1,
    b:2
}
let obj2 = {
    ...obj1,
    c:3
}
console.log(obj2) //{a: 1, b: 2, c: 3}
obj1.a = 6
console.log(obj1,obj2) //{a: 6, b: 2} {a: 1, b: 2, c: 3} 证明是深拷贝
```
> rest
``` javascript
let obj = {
    name:'xxx',
    age:18,
    id:10,
    sex:'male',
    hobby:'dance'
}
let {name,id,...rest}=obj
console.log(name) //'xxx'
console.log(id) //10
console.log(rest)//{age: 18, sex: "male", hobby: "dance"}
```
# [正则] dotAll 命名分组捕获 后行断言