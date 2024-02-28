

## 系统要求

Node.js v20+

## 安装

如果必要自己切换npm源。

```sh
$ npm i -g minecat
```

## 用法

### 查看help

2种情况会触发help

- --help或者-h
- 无任何子命令

![image](https://github.com/npmstudy/minecat/assets/26357769/e63d4f16-b363-420e-97fd-fab6fa98ff2a)

### 自定义模版：config命令

先看看help

![image](https://github.com/npmstudy/minecat/assets/26357769/51f60033-fc79-409b-b023-56d8cd186f98)

查看当前的模版

![image](https://github.com/npmstudy/minecat/assets/26357769/70a7de20-27e8-4e43-a5f7-3379a2139c00)

添加模版和使用

![image](https://github.com/npmstudy/minecat/assets/26357769/0e397ebc-3793-406e-8307-8d17baf0a5b2)

这其实非常实用的技能。

如果想定制模版，可以参考下面这些仓库，自己fork就可以用了。

- "Node.js": "https://github.com/npmstudy/your-node-v20-monoreopo-project",
- React: "https://github.com/npmstudy/your-vite-react-monoreopo-project",


### 创建项目：init命令

![image](https://github.com/npmstudy/minecat/assets/26357769/b1e84499-dbff-43f3-ae2a-9f928da94f18)

init子命令用法，只有一个参数<项目名称>，可选的。

```sh
$ minecat init
```
or

```sh
$ minecat init yourproject
```

这2种方式都一样。只是有了如果填了<项目名称>，在prompts里就不需要重新填写

![image](https://github.com/npmstudy/minecat/assets/26357769/a0997c9a-f0bd-41b5-ab9c-3d29d774e841)

- 默认只有3种模版，后面再看是否添加。这里选择Node.js

![image](https://github.com/npmstudy/minecat/assets/26357769/ffd4071c-9619-45f2-b47f-a544a14d3238)

- 因为之前输入了abc，所以这里默认就是abc，如果没写的话就是默认的yourproject

![image](https://github.com/npmstudy/minecat/assets/26357769/a608b400-e182-4fad-8def-48c4df2554cf)

- 一个简单的确认步骤。便于快速取消。

![image](https://github.com/npmstudy/minecat/assets/26357769/cb949997-2f1b-4e0d-8532-becc40820a0b)

至此，你就完成了项目创建。

### 增加项目模块：add命令

![image](https://github.com/npmstudy/minecat/assets/26357769/86095b7d-e955-404d-84f5-6862f47914a8)

add子命令用法，只有一个参数<模块名称>，可选的。

注意add只能在minecat项目里使用。
![image](https://github.com/npmstudy/minecat/assets/26357769/f01e860c-e00e-4249-b0b7-c97d35278451)
判断是否minecat项目，看package.json里的这个字段。

因为pnpm的约定是packages下面是多个模块，每次拷贝一个模版，很烦。所以才有了这个快速添加子模块的功能。

![image](https://github.com/npmstudy/minecat/assets/26357769/0c732010-8f8e-4fce-89fc-93af2bd642f4)

填写模块名称，如果add后面有就不用填了。

![image](https://github.com/npmstudy/minecat/assets/26357769/8cc93f8c-388c-4fc7-8cb5-f3bec44851dc)

此处的lib、lib2、your-node-v20-monoreopo-project是来着Node.js模版里的2个模块。选一个即可。

![image](https://github.com/npmstudy/minecat/assets/26357769/207bb037-f3a6-40af-89bc-b59813153075)

同上，一个简单的确认步骤。便于快速取消。

![image](https://github.com/npmstudy/minecat/assets/26357769/117561b8-7f42-489b-a483-74ac5118d6c3)

至此，你就完成了woshimokai这个子模块的创建。

### 安装依赖：install命令

平时使用pnpm，我很讨厌这个add命令。又臭又长

```
$ pnpm add debug --filter minecat -P
```

为了解决这个问题，就有了install这个命令。注意，install命令也只能在minecat项目里使用。

![image](https://github.com/npmstudy/minecat/assets/26357769/b0b4ead9-3ebb-4001-82bf-d66414501166)

先填写要安装的包，可以是多个，空格分割即可。

![image](https://github.com/npmstudy/minecat/assets/26357769/6970604f-2e61-4ca3-ad65-0eb181c749b4)

选择给哪个具体的packages/xxxx安装。

![image](https://github.com/npmstudy/minecat/assets/26357769/d453888b-7f6c-46dd-9a5a-b2f930cc538d)

同上，一个简单的确认步骤。便于快速取消。

![image](https://github.com/npmstudy/minecat/assets/26357769/b32ac125-447f-4530-b604-12799025901c)


至此，你就完成了给lib这个子模块安装debug和ms模块，prod依赖里。


### 运行某个npm script脚本：run命令

平时使用pnpm dev是比较多的，但如果script很多就很蛋疼了。


为了解决这个问题，就有了run这个命令。注意，run命令也只能在minecat项目里使用。

![image](https://github.com/npmstudy/minecat/assets/26357769/031b53d6-e69c-49a0-9856-4fe1b68c6327)

直接选，会更直接。

![image](https://github.com/npmstudy/minecat/assets/26357769/bf8f231b-dd8e-4b32-b540-c8c46cf470b5)

至此，你就完成了run script。






