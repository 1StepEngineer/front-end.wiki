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
> 命名分组捕获
``` javascript
//es5 写法
const t = '2019-06-07'.match(/(\d{4})-(\d{2})-(\d{2})/)
console.log(t) //["2019-06-07", "2019", "06", "07", index: 0, input: "2019-06-07", groups: undefined]
console.log(t[1]) //2019
console.log(t[2]) //06
console.log(t[3]) //07

//es9 写法
const t1 = '2019-06-07'.match(/(?<year>\d{4})-(?<month>\d{2})-(?<day>\d{2})/)
console.log(t1)//["2019-06-07", "2019", "06", "07", index: 0, input: "2019-06-07", groups: {…}]
console.log(t1.groups.year) //2019
console.log(t1.groups.month)//06
console.log(t1.groups.day)//07
```