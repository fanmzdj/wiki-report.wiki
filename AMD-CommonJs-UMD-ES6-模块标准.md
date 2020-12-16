### AMD
AMD 是 RequireJS 在推广过程中对模块定义的规范化的产出;

```javascript
// 定义模块:

define(function () {
		return { foo: x => console.log(x) }
});

define("模块名", ["require", "exports", "依赖模块名"], function (require, exports, beta) {
    exports.verb = function() {
        return beta.verb();
        // Or:
        return require("beta").verb();
    }
});

注意：在 webpack 中，模块名只有局部作用域，在 Require.js 中模块名是全局作用域，可以在全局引用。

定义一个没有 id 值的匿名模块，通常作为应用的启动函数：

define(['jquery'], function($) {
    $('body').text('hello world');
});

```

### 

### CMD

```javascript
define(function(require, exports, module) {
    var $ = require('jquery');
    var Spinning = require('./spinning');
    exports.doSomething = function() {};
    module.exports = function() {};
})
```





CommonJs

```javascript
// 引入模块
require("module");
require("../file.js");
// 导出模块
exports.doSomething = function() {};
module.exports = someValue;
```