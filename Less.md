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
 }
 #right{background:green;}
}
```