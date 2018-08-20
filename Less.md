``` html
<div id="main">
  <div id="left"></div>
  <div id="right"></div>
</div>
```
# 嵌套
``` css
#main{background:red;
 #left{background:yellow;
   &:hover{background:gray;} /*** &的使用 ***/
   &.active{font-weight:700} /*** 只有在active前加上&才能实现 #left.active的效果 ***/
 }
 #right{background:green;}
}
```