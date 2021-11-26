## 基础概念

**聚合SDK概念解释(下称EasyAdsSDK)**: EasyAdsSDK是对广点通,穿山甲, 百度(百青藤), 快手(快手联盟) 等广告平台SDK调度逻辑的封装, EasyAdsSDK本身并不投放广告

**渠道**: 泛指[广点通](https://developers.adnet.qq.com/doc/ios/guide), [穿山甲](https://www.csjplatform.com/union/media/union/download/detail?id=16&osType=ios),  [百度](https://union.baidu.com/miniappblog/2020/08/11/iOSSDK/), [快手](https://u.kuaishou.com/) 等广告平台及其SDK

**媒体**: 指集成了EasyAdsSDK的App及开发者

## 为何选择EasyAdsSDK

### 1. 广告资源丰富, 填充率高

与单独集成某一个渠道相比, EasyAdsSDK 能充分发挥各个平台的优势, 当某一渠道没返回广告时,  EasyAdsSDK会自行加载其他渠道的广告, 尽可能的提高开发者的收益!

### 2. 集成简单, 开发成本低

EasyAdsSDK采用cocoapods集成的方式, 并且可以通过podfile对各个渠道选择性安装, 开发者无须进行二次开发, 直接调用EasyAdsSDK封装的上层接口即可!

### 3. 支持流量分组

与单独集成某一个渠道相比, EasyAdsSDK 支持流量分层, 可以把App的流量按比例分布到各个渠道当中, 帮助开发者寻求流量变现的最优解!

### 4. 完全开源, 可拓展性强

EasyAdsSDK完全开源,  且拓展性强, 如果EasyAdsSDK不能满足开发者需求的话, 可自行更改内部逻辑,满足自己的需求

### 5. 免费, 安全

EasyAdsSDK内部没有任何的接口上报, 不获取开发者及用户的任何信息, 如果开发者愿意, 完全可以私有化部署到自己的平台


