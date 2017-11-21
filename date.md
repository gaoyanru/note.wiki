## 基础方法
### var date = new Date() 获取当前时间 *标准格式*
#### new Date(可接收参数) 如 new Date("2017-09-22")相当于先调Date.parse()转成毫秒数再调new Date()
```
var d = new Date("2017-10-22")
var date = new Date()
var f = new Date('1505865600000')
```
### date.getFullYear() 获取年
### date.getMonth() 获取月(0~11)
### date.getDate() 获取日
### date.getDay() 获取星期(0~6)
### date.getHours() 获取时
### date.getMinutes() 获取分
### date.getSeconds() 获取秒
### 
