## 安装依赖
```node
yarn add babel-plugin-import --dev
yarn add zarm@alpha
```

## umi的配置文件中加入babel插件的设置
```js
// .umirc.js
export default {
  extraBabelPlugins: [
    ['import', { libraryName: 'zarm', libraryDirectory: 'es', style: 'css' }, 'zarm'],
  ]
};
```