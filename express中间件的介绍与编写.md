中间件是 express 的一大特色，express 就是围绕着路由和中间件展开的后端框架。所以有必要对 express 中间件的知识进行梳理。（ 其实文档写的已经很好了 ）

### 什么是中间件

中间件首先是一个函数，它可以接触到 req , res 对象，以及在整个请求响应过程中的下一个中间件函数（ 通过这个中间件函数由`next`指定 ），从这个定义来看，说明中间件的顺序是很重要的 

### 中间件能干嘛

> 中间件主要应用在HTTP方法上，我的感觉就类似于击鼓传花吧，传花的过程中你可以做点啥。然后要么花栽你手里，要么你得指定下一个你要传给谁

- 运行任何代码
- 处理请求对象和响应对象
- 结束一次响应
- 调起下一个中间件

### 编写中间件

中间件这么能干，在express里面多加运用，会让你使用的很爽。 编写中间的时候要注意：如果当前中间件没有结束这一次响应，那么一定要调用`next()`将控制权交给下一个中间件函数。不然的话，该请求将会一直悬挂，得不到处理。

eg:

```javascript
var myLogger = function (req, res, next) {
  console.log('LOGGED')
  next()
}
```

Configurable middleware

```javascript
module.exports = function(options) {
  return function(req, res, next) {
    // Implement the middleware function based on the options object
    next()
  }
}
```







