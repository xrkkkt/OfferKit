# 面搭子 · OfferKit

面向开发和产品岗的浏览器扩展。输入公司和岗位，打开牛客搜索，筛选主帖里的面试问题，存到自己的练习库。默认在浏览器内完成，无需服务器或 API Key。

**[下载安装包 OfferKit.zip](https://github.com/xrkkkt/OfferKit/releases/latest/download/OfferKit.zip)** · [查看版本](https://github.com/xrkkkt/OfferKit/releases) · [反馈问题](https://github.com/xrkkkt/OfferKit/issues)

## 安装到 Edge 或 Chrome

1. 下载上方的 ZIP 并解压到准备长期保留的目录。
2. 在电脑浏览器地址栏输入 `edge://extensions/` 或 `chrome://extensions/`，打开「开发人员模式」。
3. 点击「加载解压缩的扩展」或「加载已解压的扩展程序」，选择直接包含 `manifest.json` 的 **OfferKit** 文件夹。
4. 从扩展菜单打开「面搭子」。更新时将新版文件覆盖到同一文件夹，再到扩展管理页点「重新加载」。不要先卸载，以免丢失数据。

此版本通过 Chromium 测试，Edge 桌面版预计兼容，尚未实机验证。未上架扩展商店。[微软安装指南](https://learn.microsoft.com/en-us/microsoft-edge/extensions-chromium/getting-started/extension-sideloading)

## 第一次使用

- 点击「获取面经」，试试「字节 后端」或「腾讯 产品经理」，选择对应岗位和 3 篇上限。
- 在牛客页面自行登录，或者切回扩展点「只读取公开结果」。如出现验证，请在牛客处理。关闭扩展页面会停止任务。
- 从「查看面经库」打开问题，回看原帖、收藏或加入今日计划。学习页另有三题模拟面试和 Hot 100 练习进度。

每次最多尝试读取 20 篇，按链接和规范化后的问题文本去重。搜索排序、页面变化、访问权限和关键词规则都会影响结果。内置题库含牛客、知乎的摘要和原创练习，实时获取仅支持牛客。收录日期与面试日期可能不同。

## 数据和模型

| 功能 | 数据流向 |
| --- | --- |
| 牛客搜索 | 扩展使用 scripting 和 www.nowcoder.com 站点权限，在浏览器的牛客会话中读取搜索结果与帖子正文。程序不读取账号密码或 Cookie。 |
| 本地整理 | 根据关键词和规则筛选问题，练习提示来自模板。学习进度、笔记和新增题库保存在本机扩展内。 |
| 可选 AI 整理 | 手动提供自己的 DeepSeek API Key 并授权后，每篇最多发送 16 段筛选文本到 api.deepseek.com。可能产生费用，密钥不写入本地存储。请求失败时回到本地模式。 |

仅处理有权使用的内容，遵守平台规则。筛选片段可能含个人信息，敏感内容请勿启用云端模型。模型生成的答案和追问需独立核对。学习备份不包括新增题库。卸载或清空扩展会删除本地记录。反馈问题时请勿附上密钥、个人记录或登录信息。

## 源码

直接加载仓库中的 `OfferKit/` 目录即可运行，无需构建。入口为 `manifest.json`，`open.js` 处理工具栏点击，`index.html` 和 `panel.js` 负责搜索、提取与模型调用，`study.html` 是隔离的学习页面。

项目与牛客、知乎、力扣及 DeepSeek 无官方关联。
