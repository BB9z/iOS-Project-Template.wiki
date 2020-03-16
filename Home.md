
## 使用

下载好后使用 bootstrap 脚本初始化。

## 版本变迁

这里只列举更新会影响使用，涉及兼容性的变更，并提供升级建议。
更新的细节见 [Releases](https://github.com/BB9z/iOS-Project-Template/releases)。

### 4.1

* MBFormSelectButton 支持 generics，在 Swift 中使用需修改声明；
* 颜色管理全面转用 asset catalog 管理，旧的颜色分类被移除；
* 代码组件、UI 素材的组织有调整。

### 4.0

* API 请求组件底层大升级，API 类提供了兼容接口，除了完成回调增加一个完成参数外基本无需修改，但建议尽快升级到新版接口；
* 导航样式默认无阴影，隐藏返回按钮标题。