Welcome to the estra wiki!

## 灵感与参考文档
关于scalatra讲述非常完备的文章，有些可以参考：

https://www.rectcircle.cn/posts/scala-web-scalatra%E4%B8%80/

https://www.rectcircle.cn/posts/scala-web-scalatra%E4%BA%8C/

https://scalatra.org//guides/2.7/http/routes.html

4月20日写法参考：

```
module.exports = class A {
    '/2'() {

    }

    '/name/:id'(get) {

    }

    '/name/1' (method='get', ctx) {

    }

    test(){

    }
}
```

## 框架定位
简洁而灵活的web开发框架，类似于scalatra（scala的web框架）、sinatra（ruby的web框架）。希望以es6 class的形式提供更方便的API书写方式，也希望能提供接口性能（相比于express、koa）。

## 基本功能

- **router：**
收到到客户端的请求，服务需要通过识别请求的方法（HTTP Method: GET, POST, PUT，DELETE，PATCH...）和请求的具体路径(path)来进行不同的处理。这部分功能就是路由（Route）需要做的事情——就是请求的分发，分发到不同的回调方法去处理。这里基于find-my-way库。

- **class：**
以class的形式去编写路由，希望通过更简便的方式帮助开发者快速实现api。

- **context：**
我们在项目过程中，经常需要用到在整个应用生命周期中共享的配置和数据对象，比如服务URL、是否启用某个功能特性、接口配置、当前登录用户数据等等。

- **template：**
Express框架自身集成了视图功能，提供了consolidate.js功能，可以是有几乎所有Javascript模板引擎，并提供了视图设置的便利方法。Koa需要引入co-views中间件，co-views也是基于consolidate.js，支持能力一样强大。

- **middlewares：**
对比了主要的几个框架功能方面的使用，其实区别最大，使用方式最不同的地方是在中间件的处理上。Express由于是在ES6特性之前的，中间件的基础原理还是callback方式的；而koa得益于generator特性和co框架（co会把所有generator的返回封装成为Promise对象），使得中间件的编写更加优雅。

## 迭代路径

1. 首先基于estra，支持实现CURD
2. 类似于Sinatra（ruby框架为例），能支持一个完整的工程链路（如API书写、数据库支持、测试、创建视图），完善每一块的功能
3. 基于更复杂的接口需求，思考如何添加新功能，例如：

- 更丰富的语法 https://scalatra.org//guides/2.7/http/routes.html
- 增加文件上传
- 增加中间件机制
- 增加校验机制
- 增加块参数
- 增加拦截器
- 增加正则表达式匹配路由
- 增加错误处理机制
- ……

如果有不清楚的实现机制，可以参考现有框架，探索其中的原理，让estra越来越完善。

## 代码实现
**使用：**

```js
// app.js

const estra = require('estra')
const server = estra(__dirname + '/src')

server.listen(3000, err => {
    if (err) throw err
    console.log('Server listening on: http://localhost:3000')
})



// src/a.js
module.exports = class A {
    get(path = "/") {
        return '{"message":"hello world"}'
    }
}
```

这样，启动`app.js`，我们就可以直接访问`http://localhost:3000`，看到打印 `{"message":"hello world"}`。这里的路由直接按文件夹读取，不需要额外绑定。

```js
// app.js

const index = require('./routes/index')
const users = require('./routes/users')

app.use(index.routes(), index.allowedMethods())
app.use(users.routes(), users.allowedMethods())



// routes/index.js

const router = require('koa-router')()
router.prefix('/users')

router.get('/', function (ctx, next) {
  ctx.body = 'this is a users response!'
})

module.exports = router
```

## 原理（index.js）
1. 遍历文件夹，挂载全部路由

```js
const http = require('http')
const requireDir = require('require-dir')
const flatten = require('flat')

module.exports = function (dir) {
  const router = require('find-my-way')()

  // 获取全部路由信息，注意这里是遍历传入的文件夹，并将其打平
  const all = requireDir(dir, { recurse: true })
  const objects = flatten(all)
  // console.log((all))
  // { all: { a: [Function: A], b: { a: [Function: A] } } }

  for (var i in objects) {
    // console.log(i)
    // a
    // b.a

    const Clazz = objects[i]
    // console.log((Clazz)) 
    // [Function: A]

    // 挂载路由
    mountOne(router, Clazz)
  }

  const server = http.createServer((req, res) => {
    router.lookup(req, res)
  })

  return server
}
```

2. 挂载路由

```js
function mountOne(router, Clazz) {
  // 根据类创建一个实例
  var a = new Clazz()

  var propertyNames = Object.getOwnPropertyNames(Object.getPrototypeOf(a));
  // console.log(propertyNames)
  // [ 'constructor', 'get' ]

  for (var i in propertyNames) {
    // console.log(propertyNames[i])
    // constructor
    // get

    // 拿到类中除 constructor 外的全部方法（如get、post、put、delete）
    if ('constructor' !== propertyNames[i]) {
      // console.dir(propertyNames[i].toUpperCase()) 
      // 'GET'

      // 拿到函数传入的参数，如path
      var parameters = getParameters(a[propertyNames[i]])
      // { path: '/hello/:name' }
      // { path: '/' }
      var path = parameters['path']

      var _original = a[propertyNames[i]]; // [Function: get]
      var _newfn = function () {
        var result = _original.apply(this, arguments);
        return result;
      }

      // 等价于：router.on('GET),'/',(req,res,params)=>{})
      router.on(propertyNames[i].toUpperCase(), path, (req, res, params) => {
        a.req = req
        a.res = res
        var html = _newfn.bind(a)(path, ctx = { req, res, params })
        res.end(html)
      })
    }
  }
}
```