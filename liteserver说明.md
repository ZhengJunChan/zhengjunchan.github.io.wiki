[liteserver](https://www.npmjs.com/package/liteserver)是一个轻量级的http服务器，lite-servser也可以根据代码改变自动刷新浏览器。

安装：cnpm install lite-server --save-dev

在package.json中添加命令
"scripts": {
    "dev": "npm run lite",
    "lite": "lite-server"
  }


在命令行中运行npm run dev，就可以自动打开文件
