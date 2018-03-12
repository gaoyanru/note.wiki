### CSS选择器
#### 基础选择器
- 标签 类名 Id选择器
#### 其他选择器
1. 属性选择器 a[href] img[alt] p[class="important"]等价于p.important p[class~="important"]部分选择 [abc^="def"] [abc$="def"] [abc*="def"]
img[src|="figure"]特性属性选择器
2. 后代选择器 p a {}
3. 子元素选择器 p > a
4. 相邻兄弟选择器 h1 + p /*有相同父级紧挨h1后面第一个p*/
5. 伪类选择器
