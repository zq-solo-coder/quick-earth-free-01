
QuickEarth（以下简称QE）是一个二三维一体化的Web端矢量和栅格数据渲染引擎，适用于气象、海洋、水文、环境等领域的数据可视化。目前二维版本面向个人免费开放。如需要商用或者需要三维版本，可以与我们联系购买。

**注意：个人版本默认不支持部署到服务器供多人访问，如有需要部署，可与我们获取支持部署的免费试用版本。**

### 开始之前

QE引擎本身的使用需要具备一定的前端代码开发能力，如果还不具备，建议先学习一些基础的前端开发知识。

### 快速开始

```bash
# 将代码克隆到本地，也可以在页面直接下载zip包
git clone https://gitee.com/mofangbao/quick-earth-free
# 安装依赖（建议先设置npm为国内镜像： npm config set registry http://registry.npm.taobao.org
npm install
# 启动开发调试
npm start
# 打包发布版本
npm run build
```

### 相关资源

[查看教程文档](http://book.dev.91weather.com/shelves/quickearth)

**[在线体验（支持2D和3D的在线开发）](http://qecloud.91weather.com)**

[访问示范应用Web版（二维）](https://serv.91weather.com)

扫描下方访问示范应用微信小程序版

![扫描访问小程序](./demo.qrcode.jpg)

### 关于在线平台

学习一个新的框架最好的莫过于上手体验了，因此我们特别开发了[这个在线体验的平台](http://qecloud.91weather.com)，这里有非常多的DEMO可以用来学习参考。

![DEMO平台截图](./playground.jpg)

### 关于底层库

- 二维上QE使用了[Leaflet](https://github.com/Leaflet/Leaflet)作为底层GIS框架。

- 三维上使用了[Cesium](https://github.com/CesiumGS/cesium)。

**二者均为开源项目。**