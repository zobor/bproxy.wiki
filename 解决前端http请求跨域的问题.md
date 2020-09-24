`bproxy.config.js`
```js
const config = {
  https: [],
  port: 8888,
  host: [],
};
config.rules = [{
  regx: 'http://qq.com/test',
  responseHeaders: {
    "Access-Control-Allow-Origin": "http://webm3.dz11.com",
    "Access-Control-Allow-Credentials": "true",
  },
}];
module.exports = config;
```