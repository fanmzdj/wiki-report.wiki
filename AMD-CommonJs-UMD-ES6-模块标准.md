### AMD
AMD 是 RequireJS 在推广过程中对模块定义的规范化的产出;

```javascript
// 定义模块:

// 无依赖
define(function () {
    return { doSomething: function() {} }
});
// 有依赖
define(["foo", "bar"], function (foo, bar) {
    return {
      	doSomething: function() {}
    }
});
// 
define("模块名", ["require", "exports", "依赖模块名"], function (require, exports, beta) {
    return {
      	doSomething: function() {}
    }
});

注意：在 webpack 中，模块名只有局部作用域，在 Require.js 中模块名是全局作用域，可以在全局引用。

定义一个没有 id 值的匿名模块，通常作为应用的启动函数：

define(['jquery'], function($) {
    $('body').text('hello world');
});

```
### CMD
```js
define(function(require, exports, module) {
    var foo = require('foo.js');
    var bar = require('bar.js');
    exports.doSomething = function() {};
    module.exports = function() {};
});
```
### CommonJs
```js
// 引入模块
require("foo.js");
require("bar.js");
// 导出模块
exports.doSomething = function() {};
module.exports = function() {};
```


引用参考：

[【AMD CommonJs UMD ES6 模块标准】](https://github.com/zgfang1993/blog/issues/29)

[【从模块化到认识Babel】](https://www.cnblogs.com/ceceliahappycoding/p/11032103.html)

