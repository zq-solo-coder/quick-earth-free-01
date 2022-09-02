#### 20220902 v1.0.2
- 增加二维和三维流场分析算法和相关图层，三维中支持以管线方式呈现，支持调节光照效果
- 升级坐标轴辅助工具，添加AxisLayer绘制全屏坐标轴，坐标轴绘制支持Retina高分屏
- 优化二维绘制时的鼠标状态检测，取消绘制时的拖动禁用
- 支持解析Micaps14类中的多边形部分
- WASM的等值线色斑图中增加缺测值支持
- 修正D131文件解析偏移，支持2.x版本解析
- 读取zip压缩的文件时支持逐个文件回调
- 当二维canvas图层不可见的时候不再绘制

#### 20220705 v1.0.1
- 增加了离线授权文件支持，用户可以通过获取免费授权文件在服务器部署后供其他人访问，免费授权需要保留版权信息。

#### 20220627 v1.0.0

- QuickEarth完整功能在线体验地址：

    http://qecloud.91weather.com/

- QuickEarth文档地址：

    http://book.dev.91weather.com/shelves/quickearth

- 目前QuickEarth二维版本个人用户免费（可在线和离线开发），可前往 https://gitee.com/mofangbao/quick-earth-free 下载。

- http://serv.91weather.com 体验基于QE的完整演示应用，对应小程序版本可在微信或者支付宝中搜索“QuickEarth台风路径版”

- 即将推出无需关心前端UI即可进行开发的快速开发平台（可以近似的理解为Web版的Micaps框架）