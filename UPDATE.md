<!--
 * @Author: mofangbao baoweiwei@mlogcn.com
 * @Date: 2022-09-02 11:33:40
 * @LastEditors: mofangbao baoweiwei@mlogcn.com
 * @LastEditTime: 2024-06-05 13:27:13
 * @FilePath: \quick-earth-free\UPDATE.md
 * @Description: 这是默认设置,请设置`customMade`, 打开koroFileHeader查看配置 进行设置: https://github.com/OBKoro1/koro1FileHeader/wiki/%E9%85%8D%E7%BD%AE
-->

#### 20250428 V2.1.3
fix:
- 修复页面缩放后，二维图层重绘时没有清除完整的问题


#### 20250411 V2.1.2
fix:
- 修复CPixelLayer图层有横斑问题
- 修复画垂直线进行剖面时出不来的问题
- 修复当数据的yDelta为正时，剖面CSectionLayer显示颠倒的问题
- 移动入口文件中的logger，可自行拦截设置不输出信息
- 更新cesium包，修复叠加自定义的三维图层后，站点拾取失效问题


#### 20240605 V2.1.1
add:
- CPixelLayer新增光照支持
- 增加Micaps Diamond2类数据存储的格点风场Provider
- 增加了所有二维图层对4326投影的支持
- 二维矢量图层支持lcc投影
- 增加了MDFS二进制格式的格点数据Provider
- 增加了单独的基于追踪算法的二三维等值线和色斑图层，方便进行动画播放
- 针对少数IOS15以下的设备，支持开启webp实时转换兼容
- 增加了```cs```和```all```loader，cs为ColorScale类型资源的laoder，all可以依次调用所有列出的loader进行顺序计算


update:
- 升级Cesium版本到1.116
- 重构LGridLableLayer，默认文字居中，支持在网格的任意位置显示
- 动态风场的粒子数量支持动态实时更新（不删除图层情况下）
- 动态风场支持在同一个图层下同步显示色斑图
- OPeNDAP客户端支持Byte类型数据
- PixelLayer支持不渲染文件头中定义的缺测值
- Spectra颜色初始化的时候支持颜色name方式
- 资源管理器支持一次获取所有当前资源
- ColorScale支持从资源管理器中获取
- StopRules中的数值支持通过最大最小值进行更新

fix:
- 修复二维授权标记下创建多个map实例会卡的bug
- 修复三维下的单层数据源无法实时更新的问题
- 改善了三维GeometryLayer的内存释放逻辑
- 修复了生成ColorScale时候插值为false时的异常
- 矢量图层中用到的图片支持跨域
- 修复动态风场无法多次更新Point Texture的问题


#### 20230704 v2.0.10
add:
- 增加雷达圈绘制功能
- 支持针对一个图片按照指定的经纬度绘制坐标轴和边框标题等
- 增加一个webgl绘制的线条图层
- 增加三维箭头图层，支持mask
- 三维增加格点贴地显示图层，支持动画

update:
- 二维版本在保留极小的版权标记情况下完全免费，三维版本支持本地免费学习测试
- 二维geojson图层支持全局透明度
- 资源文件中支持配置colorScale图片，支持配置格点样式
- 绘制样式类中支持获取被实例化之前的原始drawOptions
- 矢量样式配置文件中支持使用字符串函数
- 所有图层支持设置和获取可见性
- 三维VolumeLayer支持不传入camera对象（自动从context中获取）
- 动画服务支持设置开始和结束位置
- 支持非三维地图绘制的剖面
- 格点动画服务支持监听动画停止播放的消息
- 二维支持以feature为单位的碰撞检测（避免同一个feature有的label显示，有的不显示）
fix:
- 三维图层visible属性设置不生效
- 内置色标缓存错误
- 三维风场时间索引不变的情况下更新数据源不自动刷新
- 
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