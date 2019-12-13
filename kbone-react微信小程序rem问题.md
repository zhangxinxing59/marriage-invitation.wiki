## 在使用kbone+react开发微信小程序的过程中，遇到rem不管用的情况
解决办法：
将package.json里面的mp-webpack-plugin插件的版本更新至"^0.5.4"

```js
"mp-webpack-plugin": "^0.5.4",
```

然后重新安装，启用，就好啦！！！我这边的操作是：

```js
    yarn install
    yarn mp
```