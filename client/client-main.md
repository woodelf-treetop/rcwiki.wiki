## [ClientMain]()

### 写在前面

​	我们的工作，就像是搭积木一样。每个人做好自己的模块，拼接起来，成为游戏。

​	于是，开始做一件事之前，需要知道此事该放在哪个模块。

​	需要知道模块之间该怎么拼接，模块之间的界限怎么划分。

​	所以，客户端的知识，不仅是各个领域的深入深钻，也有框架结构的思考和积累。本篇以下的内容，以树形结构按模块记录所有客户端知识。此结构当持续讨论和优化。

------

### 游戏主体

​	框架描述

​	[战斗模块](client/game-module/combat)

​	[新手引导](client/guid/guid_mian)

​	[UI模块](client/UI/UI_Main)

### 游戏资源

​	[Audio](client/resource/audio)

​	[Texture](client/resource/texture)

​	[Shader](client/resource/shader)

​	[Spine](client/resource/spine)

​	[Timeline](client/resource/timeline)

​	[FX](client/resource/fx)

​	[资源检测模块](client/resource/resource-check/resource-check)

​	...

### 游戏组件

   [深度排序](client/component/depth-sort)

### 支持服务

​	[热更新与版本管理](client/surpport/hotupdate)

​	[网络模块](client/surpport/network)

​	[SDK](client/surpport/sdk)

​	[AndroidStudio](client/surpport/androidstrudio)

​	[XCode](client/surpport/xcode)

​	[iOS](client/surpport/iOS)

​	[Jenkins](client/surpport/jenkins)

​	[游戏优化](client/surpport/game-optimization)

​	[git 和 sourceTree](client/surpport/git)

​	[第三方插件](client/surpport/third-plugins)

### 公共规范

​	[命名规范](client/norms/naming-conventions)

​	[通用名词](client/norms/general-noun)

​	其他约定

### 基础知识

​	[编程语言](client/foundation/program-lang)（[C#](client/foundation/program-lang/csharp), [lua](client/foundation/program-lang/lua)）

​	[引擎工具](client/foundation/engine)（[unity](client/foundation/engine/unity), [unreal](client/foundation/engine/unreal)）

​	[编程工具](client/foundation/code-editor)（[vscode](client/foundation/code-editor/vscode)）

