### 查找符合的项目, 查找范围包括 child

```js
const data = [
  { code: "a", name: "aa" },
  {
    code: "b",
    name: "bb",
    child: [
      { code: "c", name: "cc" },
      { code: "d", name: "dd" },
    ],
  },
];

const findNode = (predicate, child, data) => {
  if (!data) return null;
  const rst = data.find(predicate);
  if (rst) return rst;

  for (const item of data.filter((x) => x[child])) {
    const x = findNode(predicate, child, item[child]);
    if (x) return x;
  }
};

console.log(findNode((x) => x.code == "c", "child", data));
const a1 = findNode((x) => x.code == "a", "child", data);
data[0].name = 123;
const a2 = findNode((x) => x.code == "a", "child", data);
console.log({ a1, a2 });
```

### 页面动态添加 js 文件

```js
const a = document.createElement("script");
a.src = "https://res.wx.qq.com/open/js/jweixin-1.6.0.js";
document.getElementsByTagName("head")[0].appendChild(a);
```

### 实现一个 flatten 函数，实现如下的转换功能

```js
const obj = {
  a: 1,
  b: [1, 2, { c: true }],
  c: { e: 2, f: 3 },
  g: null,
};
// 转换为
let objRes = {
  a: 1,
  "b[0]": 1,
  "b[1]": 2,
  "b[2].c": true,
  "c.e": 2,
  "c.f": 3,
  g: null,
};
```

```js
let obj = {
  a: 1,
  b: [1, 2, { c: true, d: [0, 1, { xx: { yy: ["a", [6, 7, 8], "c"] } }] }],
  c: { e: 2, f: 3, d: { a: "cda" } },
  g: null,
  f: () => 1,
  x: [[[0, { 1: 1 }]]],
};

const isArray = (x) =>
  x && Object.getPrototypeOf(x) == Object.getPrototypeOf([]);
const isObject = (x) =>
  x && Object.getPrototypeOf(x) == Object.getPrototypeOf({});
const getJoinChar = (x) => (isObject(x) ? "." : "");
const flatten = (data, prefix = "") => {
  if (isObject(data)) {
    let rst = {};
    Object.keys(data).forEach((m) => {
      rst = {
        ...rst,
        ...flatten(data[m], `${prefix}${m}${getJoinChar(data[m])}`),
      };
    });
    return rst;
  }
  if (isArray(data)) {
    let rst = {};
    data.forEach((x, i) => {
      rst = { ...rst, ...flatten(x, `${prefix}[${i}]${getJoinChar(x)}`) };
    });
    return rst;
  }
  return { [prefix]: data };
};
console.log(flatten(obj));
```

### 一个简单的 curry 函数

思路:

- 接受一个函数 a 作为参数, 返回一个函数 b
- 调用 b 时:
  - 如果参数长度大于 a 的参数, 调用 a
  - 如果参数长度小于 a 的参数, 继续返回 curry 函数, 同时要记录当前参数

版本 1:

```js
// 参数长度小于 a 的参数, 继续返回 curry 函数, 同时要记录当前参数
function curry(a, param = []) {
  return function () {
    console.log(param, arguments);
    let _param = [...param, ...arguments];
    if (_param.length >= a.length) return a(..._param);
    return curry(a, _param);
  };
}
```

版本 2: 每次调用返回一个全新的对象

```js
function curry(f) {
  return function () {
    let _arguments = [...arguments];
    if (typeof f === "object") {
      _arguments = [...f.params, ...arguments];
      f = f.f;
    }
    if (_arguments.length >= f.length) return f(..._arguments);
    return curry({ f, params: _arguments });
  };
}
```

版本 3: 使用 bind 记录参数

```js
function curry(a) {
  return function () {
    if (arguments.length >= a.length) return a(...arguments);
    return curry(a.bind(null, ...arguments));
  };
}
```

关于 [bind](https://developer.mozilla.org/zh-CN/docs/Web/JavaScript/Reference/Global_Objects/Function/bind)

测试

```js
function add(a, b) {
  return a + b;
}
var cadd = curry(add);
console.log(cadd(1));
console.log(cadd(1));
console.log(cadd(1)(2));
console.log(cadd(1, 2));
console.log(cadd()(1, 2));

function map(f, arr) {
  return arr.map(f);
}
curry(map)((m) => m * 2)()([1, 2, 3]);
```

### 替换第三方 js 文件中的部分数据

背景:之有个项目引入了第三方库, 但它声明了一个名为 Map 的类, 覆盖了系统自带的 Map, 出于一些原因, 暂时必须使用这个库

```js
<script>
    console.log(Map.prototype)

    fetch('/map.js')
    .then((res) => res.text())
    .then((text) => document.write(`<script>${text.replace('Map', 'MMap')}<\/script>`))
    .then(() => {
        console.log(Map.prototype)
        console.log(MMap.prototype)
    })
</script>
```
