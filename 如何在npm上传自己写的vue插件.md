## 项目初始化
通过`vue cli`构建 vue-roomReservationPlugin工程，根据需求封装了`roomRerservation.vue`的插件
## 修改配置项
### 修改`package.json`
``` javascript
{
  "name": "vue-room-res",
  "version": "4.0.4",
  "description": "A Vue.js project",
  "author": "'Mirror198829' <'412366756@qq.com'>",
  "private": false, //true 修改为 false
  //新增：若不配置，其他项目就不得用`import XX from '包名'`引用，
  //只能以包名作为起点来指定相对的路径
  "main": "dist/room-res.min.js",  
  "scripts": {
    "dev": "webpack-dev-server --inline --progress --config build/webpack.dev.conf.js",
    "start": "npm run dev",
    "build": "node build/build.js"
  },
  //新增:项目官网的url
  "homepage": "https://github.com/Mirror198829/vue-roomReservationPlugin",
  //新增：指定代码所在的仓库地址
  "repository": {
    "type": "git",
    "url": "https://github.com/Mirror198829/vue-roomReservationPlugin.git"
  }, 
  //新增：指定关键字
  "keywords": [
   "vue",
   "roomReservation"
  ], 
  "dependencies": {……},
  "devDependencies": {……},
  "engines": {
    "node": ">= 6.0.0",
    "npm": ">= 3.0.0"
  },
  "browserslist": [……]
}
```