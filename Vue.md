# 请谈谈Vue中的MVVM模式
MVVM全称是Model-View-ViewModel。
Vue是以数据驱动视图，Vue自身将DOM和数据进行绑定，一旦创建绑定，DOM和数据将保持同步。 ViewModel是Vue的核心，它是Vue的一个实例。Vue实例时作用域某个HTML元素上的这个HTML元素可以是body，也可以是某个id所指代的元素。
# Vue如何实现数据双向绑定？
DOMListeners和DataBindings是实现双向绑定的关键。DOMListeners监听页面所有View层DOM元素的变化，当发生变化，Model层的数据随之变化；DataBindings监听Model层的数据，当数据发生变化，View层的DOM元素随之变化。
# 如何理解Vue的生命周期
# 组件相关
# `v-show`和`v-if`的区别
`v-show`:指令是通过修改元素的display属性让其显示或者隐藏  
`v-if`:直接销毁和重建DOM达到让元素显示和隐藏的效果
# `<keep-alive>`的作用是什么?
<keep-alive></keep-alive> 包裹动态组件时，会缓存不活动的组件实例,主要用于保留组件状态或避免重新渲染。  
比如有一个列表和一个详情，那么用户就会经常执行打开详情=>返回列表=>打开详情…这样的话列表和详情都是一个频率很高的页面，那么就可以对列表组件使用<keep-alive></keep-alive>进行缓存，这样用户每次返回列表的时候，都能从缓存中快速渲染，而不是重新渲染。
