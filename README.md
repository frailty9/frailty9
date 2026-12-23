<div align="center">
  <h1>花殇 · dylan</h1>
  <p><strong>全栈开发者 · AI Agent 与 Java 基础设施</strong></p>
  <p>
    <a href="https://github.com/frailty9">GitHub</a> ·
    <a href="https://gitee.com/frailty">Gitee</a> ·
    <a href="https://central.sonatype.com/namespace/io.github.frailty9">Maven Central</a> ·
    <a href="mailto:ydl9263@qq.com">ydl9263@qq.com</a>
  </p>
</div>

## 一些学习项目

这些项目是我边做边学的记录。下面这三个，我花的时间最多。

### [FrameGen](https://github.com/frailty9/FrameGen) · Java 代码生成器

做 FrameGen 时，我先学着用 JDBC 读取表结构，把数据库字段类型映射到 Java 类型，再设计模板，生成 Entity、Mapper 和 Service。后来，我又研究了怎样用 SPI 让使用者定制生成逻辑，怎样把生成器接入 Spring 和 Solon，最后把组件打包发布到了 Maven Central。

[![FrameGen 的 MyBatis-Plus Spring Starter 在 Maven Central 上的版本](https://img.shields.io/maven-central/v/io.github.frailty9/framegen-spring-starter-mybatis-plus?label=Maven%20Central&logo=apachemaven&logoColor=white&style=flat-square&color=2147c9&labelColor=475569)](https://central.sonatype.com/artifact/io.github.frailty9/framegen-spring-starter-mybatis-plus)

### [ForgeBot](https://github.com/frailty9/ForgeBot) · 群组 AI 助手

ForgeBot 是我第一次用 Go 写服务。我一边琢磨机器人该参考哪些群聊记录、什么时候接话，一边尝试用领域驱动设计（DDD）划分模块职责。做 Vue 管理界面时，我也练习了前后端联调。

起初，很多技术方案还没定，我给几乎每个环节都抽了接口。正式发布前回头梳理，发现不少接口只有一个实现。对于方案已经明确、也不太需要替换的部分，我就去掉了多余的抽象。这次经历让我养成了一个习惯：加一层接口之前，先想想它要应对什么变化。

### [ble-hr-viewer](https://github.com/frailty9/ble-hr-viewer) · Android 心率悬浮窗

看游戏直播时，我觉得能看到主播的实时心率很有意思，就给自己做了个 Android 悬浮窗，玩游戏时也能看到自己的心率。为此，我学着通过低功耗蓝牙（BLE）连接设备、解析心率数据，用 Kotlin 和 Jetpack Compose 管理界面状态，也研究了断线后怎么重连、什么时候该释放连接。

## 其他学习项目

| 项目 | 用途 | 主要学习内容 |
| :--- | :--- | :--- |
| [portfolio](https://gitee.com/frailty/portfolio) | 个人作品集 | 为作品资料设计数据模型，让管理端和展示页共用一份数据，再把 Vue 3 页面和 Solon 服务打包成一个 JAR 部署。 |
| [docforge](https://gitee.com/frailty/docforge) | AI 文档生成器 | 用 Node.js 和 TypeScript 自动整理项目文件、调用模型并输出文档，研究怎样筛选上下文、改进提示词，减少文档中的遗漏和错误。 |
| [java-solon-starter](https://gitee.com/frailty/java-solon-starter) | Java 脚手架 | 回顾搭建 Solon 项目时反复做的工作，判断哪些配置和代码值得放进脚手架，哪些留给具体项目处理。 |
| [campus-memo](https://github.com/frailty9/campus-memo) | 校园备忘录 | 从微信小程序的页面生命周期、组件通信和数据绑定学起，再用云函数和云数据库读写备忘录。 |
| [goulai-shop](https://gitee.com/frailty/goulai-shop) | 宠物用品商城 | 顺着选购、加购物车到下单的流程，学习用 Django ORM 表达用户、商品和订单之间的关系。 |
| [shopping-uni-app](https://gitee.com/frailty/shopping-uni-app) | 多端商城 | 熟悉 uni-app 的页面跳转与组件复用，练习在商品详情页和购物车之间同步状态，处理不同平台的界面差异。 |

## 常用技术

**编程语言** &ensp;
![](assets/dots/go.svg)&nbsp;Go &ensp;
![](assets/dots/java.svg)&nbsp;Java &ensp;
![](assets/dots/kotlin.svg)&nbsp;Kotlin &ensp;
![](assets/dots/python.svg)&nbsp;Python &ensp;
![](assets/dots/typescript.svg)&nbsp;TypeScript

**后端与数据** &ensp;
![](assets/dots/agent-core.svg)&nbsp;Agent&nbsp;Core &ensp;
![](assets/dots/spring-boot.svg)&nbsp;Spring&nbsp;Boot &ensp;
![](assets/dots/solon.svg)&nbsp;Solon &ensp;
![](assets/dots/django.svg)&nbsp;Django &ensp;
![](assets/dots/mysql.svg)&nbsp;MySQL &ensp;
![](assets/dots/postgresql.svg)&nbsp;PostgreSQL &ensp;
![](assets/dots/redis.svg)&nbsp;Redis

**前端与客户端** &ensp;
![](assets/dots/vue.svg)&nbsp;Vue &ensp;
![](assets/dots/uni-app.svg)&nbsp;uni-app &ensp;
![](assets/dots/tailwind.svg)&nbsp;Tailwind&nbsp;CSS &ensp;
![](assets/dots/sass.svg)&nbsp;Sass &ensp;
![](assets/dots/compose.svg)&nbsp;Jetpack&nbsp;Compose

**构建与部署** &ensp;
![](assets/dots/vite.svg)&nbsp;Vite &ensp;
![](assets/dots/unicloud.svg)&nbsp;uniCloud &ensp;
![](assets/dots/nginx.svg)&nbsp;Nginx &ensp;
![](assets/dots/docker.svg)&nbsp;Docker &ensp;
![](assets/dots/devops.svg)&nbsp;DevOps

**AI Agent** &ensp;
![](assets/dots/agent-loop.svg)&nbsp;Agent&nbsp;Loop &ensp;
![](assets/dots/tool-calling.svg)&nbsp;Tool&nbsp;Calling &ensp;
![](assets/dots/skill.svg)&nbsp;Skill &ensp;
![](assets/dots/mcp.svg)&nbsp;MCP
