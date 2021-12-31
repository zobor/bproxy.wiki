如果你对bproxy的配置规则还不熟悉，需要IDE的提示，可以这样配置。

将bproxy安装到你的项目中。
```bash
npm i bproxy -D
```

配置文件添加如下：
```js
const { setConfig } = require('bproxy');

const config = setConfig({
  port: 8888,
  rules: [],
});

module.exports = config;
```

这样你在编写config的过程中就会有提示了。