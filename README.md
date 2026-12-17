# Blade 嵌入与交付工作区

先看问题出现在哪一层。同一个页面可以同时包含父系统、嵌入页和产品界面，三处的代码各自维护。

## 从现象找代码

| 要处理的内容 | 先看哪里 | 核对项 |
| --- | --- | --- |
| 外层菜单、登录后打开哪个页面 | [集成壳](public-service/src/) | 路由和传给嵌入页的参数 |
| 嵌入页路由、模块切换、页面大小 | [嵌入页](blade-product/embed-app/src/) | 页面选择、内层地址和滚动区域 |
| 嵌入页服务端接口 | [服务入口](blade-product/embed-app/serve.py) | 先区分静态资源、反向代理和本地处理的请求 |
| iframe 授权消息 | [授权桥](blade-product/blade-iframe-plugin/README.md) | 父页面发票、消息来源和内层接收 |
| 插件提供的样式和交互 | [界面插件](blade-product/blade-ui-plugin/README.md) | 确认目标页面加载了哪个版本，区分产品原生组件与插件 |
| 离线安装和打包 | [安装脚本](deploy/arm-offline/install.sh) · [打包入口](deploy/arm-offline/pack.py) | 目标架构、包内文件清单和安装位置 |

## 先定位再修改

1. 先在浏览器确认出问题的页面属于哪一层。外壳看菜单和地址，嵌入页看模块分派，内层再查产品组件或插件。
2. 对照 [集成壳说明](public-service/README.md) 和 [嵌入页说明](blade-product/embed-app/README.md) 找启动方式。在对应项目目录执行命令。
3. 插件版本分别读取 [UI VERSION](blade-product/blade-ui-plugin/VERSION) 和 [iframe VERSION](blade-product/blade-iframe-plugin/VERSION)。交付时由安装流程注入，避免把插件固化到产品镜像。
4. 提交前检查变更范围。运行凭据、登录状态、构建缓存和交付包留在本地。更新镜像前核对目标环境与实际运行的镜像标识，保留回滚记录。

BA 和 Hub 的原生功能在各自的源码仓库维护。若直接访问产品页也能复现问题，先检查对应产品的组件和接口。
