
##### 演示版：
- 可以理解为试用版或体验版，免费使用，通常来自引擎服务商官网提供的体验服务
- PandaOCR默认使用演示版，即软件运行后直接就可以用，不需要填写KEY（这里的KEY不是捐助版KEY，请注意）
- 通常大部分演示版不支持指定识别语言，只有自动识别，有些只支持中英文，有的支持多语种，具体请自行逐个尝试
- 既然是演示版，那可能会有一些不稳定或频繁使用限制，建议您改用下面会说到的API版

##### API版：
- 可以理解为付费版或注册版，但多数API版并不需要花钱购买，像百度的接口只要注册都会赠送几乎用不完的免费额度
- API版相比演示版会更快速和稳定，如果使用频繁请务必转用API版，把演示版留给那些只是偶尔用用的人
- 通常大部分API版支持指定识别语言，当然也支持自动识别，具体支持哪些语言可以参考相应接口的官方开发文档
- 批量识别功能由于稳定性的需要，只限使用API版接口，请再次特别注意

#### 如何启用API版，两种方法（以百度OCR为例）：
##### 1. 修改配置文件

- 修改引擎版本，找到你需要的引擎版本，修改后面的数值，通常1为API版，如图：
- ![](https://raw.githubusercontent.com/miaomiaosoft/PandaOCR/master/images/Tutorial/API%E7%89%881.jpg)
- 接下来填写你从百度那获得的APIKEY和SECRETKEY，以“|”符号分隔，如图：
- ![](https://raw.githubusercontent.com/miaomiaosoft/PandaOCR/master/images/Tutorial/API%E7%89%882.jpg)
- 保存配置文件，重启PandaOCR

##### 2. 在程序界面上启用或切换
- 鼠标左键点击引擎组合框，选择百度OCR，如图：
- ![](https://raw.githubusercontent.com/miaomiaosoft/PandaOCR/master/images/Tutorial/API%E7%89%883.jpg)
- 鼠标右键点击引擎组合框，弹出版本切换窗口，修改版本和KEY，如图：
- ![](https://raw.githubusercontent.com/miaomiaosoft/PandaOCR/master/images/Tutorial/API%E7%89%884.jpg)
- 点击确定按钮后即切换至API版

#### 那问题来了，如何申请或注册API版接口需要的ID和KEY？
- 参考视频：https://www.bilibili.com/video/BV1Vt4y1U7Es?p=2 （由于新版变更了KEY填写格式，所以只参考视频里的注册部分！）
- 也可参考专业版的教程：https://support.qq.com/products/322047/faqs/93789（只参考注册部分）
- 各接口注册网址：https://github.com/miaomiaosoft/PandaOCR#api版接口申请默认使用免费的演示版--演示版和api版区别