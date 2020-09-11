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