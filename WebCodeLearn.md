# WebCodeLearn

## Base

* 基本框架：

  ```html
  <html>
      <head>
      </head>
      
      <body>
      </body>
  </html>
  ```

* 标签
  1. 标题：`<h1>~<h6>`
  
     快捷生成`h$*6`
  
  2. 段落：`<p></p>`
  
  3. 换行：`<br />`
  
     可用于不换段落间的换行
  
  4. 水平线：`<hr>`
  
     可带修饰参数color, size, width, align(用于左右中对齐，默认居中)
  
  5. <a id="img">图片：`<img src="element">`</a>
  
      element可为url或者目录，可带参数width, height, alt(用于图片加载失败后在图片后方的提示), title(鼠标悬停于图片上时的提示)
  
  6. 超文本链接：`<a href="url">content</a>`
  
     content可以是目录或者`<img>`等
  
  7. 文本(可叠加嵌套)：
  
     * `<em></em>`<em>着重字体</em>
     * `<b></b>`<b>粗体字体</b>
     * `<i></i>`<i>斜体字</i>
     * `<strong></strong>`<strong>加重语气</strong>
     * `<del></del>`<del>添加横杆(删除)</del>
     * `<span></span>`<span>无特定含义</span>
  
  8. 列表(可无限套娃)：
  
     * 有序列表：
  
       ```html
       <ol>
           <li>first</li>
           <li>seconder</li>
       </ol>
       ```
  
       ol可带修饰参数type(1, a, A, i, I默认为1)，快捷输入为`ol>li*num`
  
     * 无序列表：
  
       ```html
       <ul>
           <li>first</li>
           <li>seconder</li>
       </ul>
       ```
       
       ul可带修饰参数`type="type"`(disc实心圆, circle空心圆, square小方块, none不显示)，快捷输入为`ul>li*num`
  
  9. 表格：
  
     ```html
     <table>
         <tr>
             <td>单元格1.1</td>
             <td>单元格1.2</td>
         </tr>
         <tr>
             <td>单元格2.1</td>
             <td>单元格2.2</td>
         </tr>
     </table>
     ```
  
     table可带修饰参数`border="num"`(边框像素，默认0), `width="num"`, `height="num"`。快捷键`table>tr\*RowNum>td*DataNum{content}`
  
     td可带修饰参数`rowspan="num"`(垂直合并)和`colspan="num"`(水平合并)
  
  10. 表单：
  
     ```html
     <form>
         <input type="text">
         <input type="submit">
     </form>
     ```
  
     form可带参数`action='url'`(服务器地址), `name="text"`(表单名称), `method="type"`(get和post)
  
     input可带type(text(输入框), submit(提交按钮，后可加value更改按钮显示文本，也可用`<button>text</button>`代替。点击按钮会把form的内容提交到action的服务器), password(密码输入，用小圆点显示))
  
  11. 容器：`<div id="text"></div>`
  
  12. <a id="css链接">CSS链接</a>：`<link rel="stylesheet" type="text/css" href="xxx.css">`
  
* 元素

  1. 块元素：独占一行，上下排序，可添加width和height参数

     Eg:div, form, h1~h6, hr, p, table, ul......

  2. 内联元素(行内元素)：默认左右紧凑排序

     Eg:a, b, em, i, span, strong......

  3. 行内块级元素：默认左右紧凑排序但是可添加width和height参数

     Eg:button, img, input......

## CSS

* 样式表

  1. 内部样式表（写在 `<style>` 标签中）

     ```html
     <head>
         <style>
             selector{
                 property: value;
             }
         </style>
     </head>
     ```

  2. <a id="行内样式">内联样式表</a>

     ```html
     <element style="property:value;">content</selector>
     ```

  3. 外联样式表

     ```html
     selector {
         property: value;
     }
     ```

     通过[link标签](#css链接)链接

* 选择器

  1. 全局选择器

     ```html
     <head>
         <style>
             *{
                 property: value;
             }
         </style>
     </head>
     ```

     优先级最低

  2. <a id="元素选择器">元素选择器</a>

     ```html
     <head>
         <style>
             selector{
                 property: value;
             }
         </style>
     </head>
     ```

  3. <a id="类选择器">类选择器</a>

     ```html
     <head>
         <style>
             .ClassName1{
                 property: value;
             }
             .ClassName2{
                 property: value;
             }
         </style>
     </head>
     ...
     <element class="ClassName1 ClassName2">content</selector>
     ```

     name仅可用字母，-和数字组成，且不由数字开头

  4. <a id="ID选择器">ID选择器</a>

     ```html
     <head>
         <style>
             #idName{
                 property: value;
             }
         </style>
     </head>
     ...
     <element id="idName">content</selector>
     ```

     理论上一个id选择器只能使用一次以区分开类选择器

  5. 合并选择器

     ```html
     <head>
         <style>
             selector1,selector2{
                 property: value;
             }
             
         </style>
     </head>
     ```

  6. 选择器优先级

     [行内样式](#行内样式)>[ID选择器](#ID选择器)>[类选择器](#类选择器)>[元素选择器](#元素选择器)

* 属性

  * 字体属性

    1. <a id="字体颜色">颜色属性</a>

       ```html
       color="color"
       color: #FFFFFF
       color: rgb(255,255,255)
       color: rgba(255,255,255,1)
       ```

    2. 字体大小

       ```html
       font-size: numpx
       ```

       Chrome能接受的最小为12px

    3. 字体粗细

       ```html
       font-weight: type
       ```

       type可取nomal, bold(粗体), bolder(更粗体), lighter(更细体), num(100~900)

    4. 字体样式

       ```html
       font-style: type
       ```

       type可取nomal, italic

    5. 字体

       ```html
       font-family: "type"
       ```

       type可取Microsoft YaHei, Simsun, SimHei......

  * 背景属性

    1. 背景大小

       ```html
       width: numpx
       height: numpx
       ```

    2. 背景颜色

       ```html
       background-color: color
       ```

       color与[字体颜色](#字体颜色)形式相同

    3. 背景图片

       ```html
       background-image: url("url")
       ```

       图片传入形式参考[\<img>](#img)的用法

    4. 背景图片填充方式

       ```html
       background-repeat: type
       ```

       type可为repeat(默认), repeat-x(只水平平铺), repeat-y(只垂直平铺), no-repeat(不平铺)

    5. 背景图片大小

       ```html
       background-size: type
       ```

       type可取length(设置宽度高度，第一个值为宽度，第二个为高度，仅设置一个另一个默认为auto)
    
       ，percentage(设置相对区域位置的百分比，同上)，cover(保持比例不变，缩放至完全覆盖的背景，可能导致部分图片内容消失)，contain(保持照片比例不变，缩放至最大，背景可能留白，图片内容完整)
    
    6. 背景图像初始位置
    
       ```html
       background-position: type
       ```
    
       type可取 
    
       * left, center, right, bottom, top的正常组合；
       * x% y%，x为水平位置，y为竖直位置，默认0% 0%, 只指定一个另一个为50%
       * xpos ypos，x为水平位置，y为竖直位置，单位为像素
    
  * 文本属性
  
    1. 文本位置
  
       ```html
       text-align: type
       ```
  
       type可为left, center, right
  
    2. 文本修饰
  
       ```html
       text-decoration: type
       ```
  
       type可为overline, line-through, underline
  
    3. 文本大小写
  
       ```html
       text-transform: type
       ```
  
       type可为uppercase(全部大写), capitalize(首字母大写), lowercase(全部小写)
  
    4. 文本首行缩进
  
       ```html
       text-indent: numpx
       ```
  
  * 表格属性
  
    1. 边框
  
       ```html
       border: numpx type color
       ```
  
       type可为solid(实线), dashed(虚线), dotted(点线), double(双实线), none(无边框)
  
       [color](#字体颜色)参考颜色属性的表达
  
       border加在table只有最外围会有边框，添加再td只有单元格会有边框，可叠加
  
    2. 折叠边框
  
       ```html
       border-collapse: collapse
       ```
  
       把有重叠的边框合并为一起
  
    3. 表格宽度高度
  
       ```html
       height: numpx
       width: numpx
       ```
  
       同样可以选择作用与table还是td
  
    4. 表格文字对齐
  
       ```html
       td{text-align: right;}
       td{height: numpx;vertical-align: bottom;}
       ```
  
  * 关系选择器
  
    1. 后代选择器
  
       ```html
       tag1 tag2
       ```
  
       对tag1里所有tag2全部有效，不管是子代还是孙代...
  
    2. 子元素选择器
  
       ```html
       tag1>tag2
       ```
  
       只对tag1的子代tag2有效，对孙代等无效
  
    3. 相邻元素选择器
  
       ```html
       tag1+tag2
       ```
  
       只对紧跟在tag1后面的一个tag2有效，前面或者后面相隔都无效
  
    4. 一般兄弟选择器
  
       ```html
       tag1~tag2
       ```
  
       只对同一父级元素下，以及处于其后面的标签有效，如果不同父标签，如后为\<ul>\</ul>里的子标签无效
  
* 模型

  * CSS盒子模型

    ```html
    <style>
        
    	Margin
        Border
        Padding
        Content
    
    </style>
    ```

    Margin(外边距)：区域与另一个区域中间的空白留白区域，只填写一个数值默认上下左右，填写两个值按照上下和左右排列

    Border(边框)：内容外的边框参数，后可加color，typeOfLine，width

    Padding(内边距)：内容外部按照背景颜色进行填充，只填写一个数值默认上下左右，填写两个值按照上下和左右排列

    Content(内容)：定义内容的参数，文本和图像

    