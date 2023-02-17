# [zdjl.UI-boot](https://github.com/thx114/zdjl.UI-boot)
## 这是什么?
这是一个自动精灵的js功能延伸，用于用户在此软件上更轻易部署自己的ui功能

## 他能做什么?
同步ui对象的属性与全局变量对应，使得能动态修改ui对象的属性，从而可以动态变化ui

## 部署
  **你有几个选择：**
* 将just.js塞入自动精灵的运行js代码动作中
* 将just.js存放本地，再由js读取
  ```
  zdjl.runActionAsync({type:'运行JS代码',jsCode:require('fs').readFileSync('/storage/emulated/0 <just.js文件路径>')+''})
  ```
* 直接在自动精灵的运行js代码动作中读取网络文件:
  ```
  require('https').get('https://raw.githubusercontent.com/thx114/zdjl.UI-boot/master/just.js', (res) => {
      let data = '';
  res.on('data', (chunk) => {data += chunk;});
  res.on('end', () => {
    zdjl.runActionAsync({type: "运行JS代码", jsCode: data })
    });
  }).on('error', (err) => {console.log('Error: ' + err.message);});
  ```


