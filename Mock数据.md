`bproxy.config.js`
```js
const config = {
  https: [],
  port: 8888,
  host: [],
};
const rand = (min, max) => parseInt(Math.random() * (max - min + 1) + min, 10);
const getRandTag = (len=3) => {
  const base = '开普勒第一定律解释了行星是以椭圆形的轨道绕太阳运动不同于圆只有一个焦点椭圆拥有两个焦点从曲线上的每一个点到另外两个点之间到距离之和是一个常数'.split('');
    const max = base.length - 1;
    return Array(len).fill().map((_, idx) => base[rand(idx === 0 ? 10 : 0, max)]).join('');
};
config.rules = [{
  regx: 'http://qq.com/test',
  response: ({response}) => {
    response.end(JSON.stringify())
  }
}];
module.exports = config;
```