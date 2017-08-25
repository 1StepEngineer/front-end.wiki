# js中return true、return false作用
return含有两种返回方式：
（1）返回函数结果
	语法：return 表达式；语句结束，返回调用函数，并且把表达式值作为函数的结果。
（2）返回false 或者 true
	return大多数情况下，为事件处理函数返回false，目的阻止默认事件行为。前提为：在同一个函数体内。return false相当于终止默认行为，return true相当于执行默认行为。例如：<a>点击，默认行为是跳转到href熟悉指定url，return false会阻止<a>的默认链接跳转事件。常用return false阻止提交表单或者继续执行下面代码。
例如：
function on(){
	alert(123);
	if(true){
		return false;
	}
	alert(345)
}
第二个alert（345），因为return false被阻止。

在一个函数体内的并行的函数能否阻止下一个函数执行 ？
例如：
on();
function on(){
	alert(123);
	over();
	alert（345）；
}
function off(){
	alert(345)
}
function over(){
	if(true){
		return false;
	}
}
不同的函数，在同一个父函数体内，return false无法阻止下个函数的执行。

# css：三角形固定代码
*  上箭头：.tip:before {content: '';display: inline-block;border:8px solid transparent;border-bottom-color:#3f95c4;}
*  下箭头：.tip:before {content: '';display: inline-block;border:8px solid transparent;border-top-color:#3f95c4;}
*  左箭头：.tip:before {content: '';display: inline-block;border:8px solid transparent;border-right-color:#3f95c4;}
*  右箭头：.tip:before {content: '';display: inline-block;border:8px solid transparent;border-left-color:#3f95c4;}

# 清浮动
.clear{ zoom:1;}
.clear:after{ content:''; display:block; clear:both;}

# 隐藏元素方法
* display:none
* position:absolute；left：-999px;
* visibility:hidden;
* opacity:0;

其中：display:none 隐藏不占位；visibility和opacity都是隐藏占位；恰当的时候选择恰当的隐藏方式

# 字体
通用写法：font-family:"Arial","Microsoft YaHei","微软雅黑","SimSun","宋体",sans-serif;
1、在Web编码中，CSS默认应用的Web字体是有限的，虽然在新版本的CSS3，我们可以通过新增的@font-face属性来引入特殊的浏览器加载字体。
　　浏览器中展示网页文字内容时，文字字体都会按照设计师在css中定义的字体族的顺序来进行显示。什么是字体族？字体族就是你在css代码中看到“font-family”的代码内的一类字体名称，例如下面这行代码：
font-family:"Comic Sans MS","幼圆","黑体",sans-serif;
 　　按照W3C标准，浏览器在解析一行代码时首先会在系统中查找Comic Sans MS字体，如果系统内存在这个字体那么浏览器就会使用Comic Sans MS字体，如果没有的话就接着查找幼圆字体，以此类推直到浏览器可以表达系统存在的字体为止。
　　注意了，“sans-serif”不是某个字体的名称，而是一种在前面叙述的字体都无效时而最终选用的字体，称为浏览器通用字体，它取决于你所用的浏览器默认的通用字体是什么，可能是“Arial”，也有可能是“Helvetica”。
　2、网页常用字体通常分为5类：serif(衬线)、sans-serif(无衬线)、monospace(等宽)、fantasy(梦幻)、cuisive(草体)，这些通用的名称允许用户代理从相应集合中选择一款字体。
　　　　serif 字体在字符笔画末端叫做衬线的小细节，这些细节在大写字母中特别明显。
　　　　sans-serif 字体在字符笔画末端没任何细节，与serif字体相比，他们的外形更简单。
　　　　monospace 字体，每个字母的宽度相等，通常用于计算机相关书籍中排版代码块。
　　　　fantasy 和 cuisive 字体在浏览器中不常用，在各个浏览器中明显的差异。
　3、网页常用字体
　　Sans-serif:
Helvetica: 被评为设计师最爱的字体，Realist风格，简洁现代的线条，非常受到追捧。在Mac下面被认为是最佳的网页字体，在Windows下由于Hinting的原因显示很糟糕。
Arial: Helvetica的「克隆」，和Helvetica非常像，细节上比如R和G有小小差别。如果字号太小，文字太多，看起来会有些累眼。Win和Mac显示都正常
Lucida Family: Lucida Grande是Mac OS UI的标准字体，属于humanist风格，稍微活泼一点。Mac下的显示要比Win下好。
Verdana: 专门为了屏显而设计的字体，humanist风格，在小字号下仍可以清楚显示，但是字体细节缺失严重，最好别做标题。
Tahoma: 也是humanist风格，字体和Verdana有点像，但是略窄一些，counter略小，曾经是Windows的标准字体，Mac 10.5之后默认也有安装。
Trebuchet MS: 为微软设计的一个humanist风格字体，个人觉得个性太过突出，用得不好会不搭。
　　Serif：
Georgia: 基本上适合正文屏显的衬线字体，非Georgia莫属了。笔画粗重，衬线明线，轮廓较大，小字体显示也很清晰，同时细节还算OK。
Times: Times是为了报纸而设计的，特点是可以在有限的空间塞进去更多的文字，笔画较弱，小字号正文屏显看起来累眼。曾经Engadget改版的时候用了Times作为正文，被骂得很惨之后换成了Georgia。
　　中文：
宋体：Win最常见的字体，小字体点阵，大字体TrueType，但是大字体并不好看，所以最好别做标题。
微软雅黑：Vista之后新引入的字体，
Cleartype之后显示效果不错，不开Cleartype发虚。
华文细黑：Mac下的默认中文。

# 自定义滚动条
#srcoll::-webkit-scrollbar{width: 8px;height: 8px;}
#srcoll::-webkit-scrollbar-thumb{background: rgba(0,0,0,0.3);border-radius: 6px}
#srcoll::-webkit-scrollbar-track{background-color: #ddd;border-radius: 6px;}
       
# 图标点击蓝光
-webkit-user-select:none;

# 打开浏览器并控制其外观
window.open("http://www.w3school.com.cn","_blank","toolbar=yes, location=yes, directories=no, status=no, menubar=yes, scrollbars=yes, resizable=no, copyhistory=yes, width=400, height=400")

# 文字超出部分加省略号
单行文字省略号
text-overflow:ellipsis;overflow:hidden;white-space:nowrap;
多行文字省略号：
高级浏览器：.box {
    display: -webkit-box;
 
    -webkit-line-clamp: 3;
 
    -webkit-box-orient: vertical;
 
    overflow: hidden;
}
}

# 屏蔽浏览器自带右键菜单
	var oSvg=document.getElementById("svgBox");
	oSvg.oncontextmenu = function(e){
	 	return false;
	}
# 事件冒泡问题
在子元素上添加代码如：
event.stopPropagation();//阻止冒泡
注：子元素和父元素必须事件名称一致，例如都为mousedown，或者click，不能写成父元素是mousedown，子元素是click，这样是无法起作用。
一个元素绑定多次同一个事件
在绑定事件前，需要先移除先前绑定的事件；
box.unbind("mousedown");

# 引入图标
<link rel="shortcut icon" href="images/favicon.ico" type="image/x-icon" />
其中，href也可以为png，jpg格式；均可以显示出来，图标大小为16px*16px

# 背景图片全屏显示（兼容IE）
.dream-light{background-size:100% 100%;filter:progid:DXImageTransform.Microsoft.AlphaImageLoader(src='./theme/default/images/TRAS/bg.png',sizingMethod='scale');}

# input type="file"修改样式
结构：<a href="#" id="upload" title="请先保存测试报告至本地再上传">上传服务器
	    <input style="display:block;width:90px;height:30px" type="file" id="file" name="file" onchange="uploadDoc()"/>
	</a>
样式：#upload{position:relative;color:#1e88c7;background:#FF9C00;margin-right:15px;overflow:hidden}
      #upload input{position:absolute;font-size:100px;left:0;top:0;opacity:0;filter:alpha(opacity=0);cursor:pointer;} 
      #upload:hover{background:#db8400}
结果：
用处：可自定义上传文件按钮样式；

# 浏览器版本监测IE提示固定格式
var Sys = {};
    var ua = navigator.userAgent.toLowerCase();
    var s;
    (s = ua.match(/msie ([\d.]+)/)) ? Sys.ie = s[1] :
    (s = ua.match(/firefox\/([\d.]+)/)) ? Sys.firefox = s[1] :
    (s = ua.match(/chrome\/([\d.]+)/)) ? Sys.chrome = s[1] :
    (s = ua.match(/opera.([\d.]+)/)) ? Sys.opera = s[1] :
    (s = ua.match(/version\/([\d.]+).*safari/)) ? Sys.safari = s[1] : 0;    
    //兼容IE12+ 
    if (Sys.ie && s[1] < 12.0){
        document.getElementById("body").innerHTML= "<div style='font-size:20px;text-align:center;margin-top:50px'>请使用谷
        歌浏览器登陆首页！</div>";
    }

# IE8下元素点击失效如何处理？
加上css样式{position:relative;}

# 清除图片缓存问题
$("#box").attr("src",userIconUrl+"?temp="+Math.random())

# 行内传递对象参数
`jsonObj={"dev":indexObj.dev,"boardIndex":indexObj.board};
basicNameHtml=[
	'<input type="text" value="'+thisObj.boardName+'" onchange="changeThisName('+JSON.stringify(jsonObj).replace(/"/g,'&quot;')+',this,\''+category+'\')"></p>'].join("");`

# 属性内文字换行
<a href=#" title="说明一&#10;说明二&#10;说明三">印象派</a> 

# textarea获取自动焦点
<textarea autofocus>
</textarea> 
如何解决tab键来回切换获取焦点的问题
关键：tabIndex；

# 父元素与子元素之间的margin-top问题
现象：父元素的盒子包含一个子元素盒子，给子元素盒子一个垂直外边距margin-top,父元素盒子也会往下走margin-top的值，而子元素和父元素的边距则没有发生变化。
解决方法：
1、修改父元素的高度，增加padding-top样式模拟（padding-top：1px；常用） 
2、为父元素添加overflow：hidden；样式即可（完美。问题：当子元素高度超出时，滚动条不显示） 
3、为父元素或者子元素声明浮动（float：left；可用） 
4、为父元素添加border（border:1px solid transparent可用） 
5、为父元素或者子元素声明绝对定位

# 父容器下n个子元素横向布局，在页面放大缩小后，子元素错位
解决办法：每个子元素的 boxsizing:border-box

# 文档监听
``` javascript
document.onreadystatechange=function(){
   document.readystate=="complete";   
//0-UNINITIALIZED：XML 对象被产生，但没有任何文件被加载。 
//1-LOADING：加载程序进行中，但文件尚未开始解析。 
//2-LOADED：部分的文件已经加载且进行解析，但对象模型尚未生效。 
//3-INTERACTIVE：仅对已加载的部分文件有效，在此情况下，对象模型是有效但只读的。 
//4-COMPLETED：文件已完全加载，代表加载成功。
}
```

