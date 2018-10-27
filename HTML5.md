# H5新特性有哪些？
#### 增加新的语义化标签
``` html
<article> <aside> <nav> <time> <progress> ……
```
#### Canvas
增加canvas标签用于图形绘制。
#### html拖放api
在html5中，拖放是标准的一部分，任何元素都能够拖放
``` html
<img draggable = "true"/>
```
拖动什么 - ondragstart 和 setData  
放到何处 - ondragover  
进行放置 - ondrop
#### 地理定位
HTML5 Geolocation API 用于获得用户的地理位置。
#### 增加Audio（音频）、Video（视频）
``` html
<audiocontrols>
<sourcesrc="horse.ogg"type="audio/ogg">
<sourcesrc="horse.mp3"type="audio/mpeg">
您的浏览器不支持 audio 元素。
</audio>

<videowidth="320"height="240"controls>
<sourcesrc="movie.mp4"type="video/mp4">
<sourcesrc="movie.ogg"type="video/ogg">
您的浏览器不支持Video标签。
</video>
```