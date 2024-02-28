## libargs

libargs是一个和astro cli风格一样的cli工具。

## 最小示例

```ts
#!/usr/bin/env node

import { join } from "desm";
import type { CliConfig } from "./src/index";

async function main(argv) {
  const { cli } = await import("./src/index");

  const cfg: CliConfig = {
    name: "minecat",
    desc: "headline",
    dir: join(import.meta.url, "./src/__tests__/", "fixtures"),
    commands: {
      add: {
        desc: "'Add an integration.'",
        fnName: "ada",
        flags: {
          "--config <path>": "Specify your config file.",
          "--root <path>": "Specify your project root folder.",
        },
      },
      init: {
        desc: "'init an integration.'",
        flags: {
          "--config1 <path>": "Specify your config file.",
          "--root1 <path>": "Specify your project root folder.",
        },
      },
      ada: {
        desc: "'ada an integration.'",
        file: "aba",
        fnName: "ada",
        flags: {
          "--config1 <path>": "Specify your config file.",
          "--root1 <path>": "Specify your project root folder.",
        },
      },
    },
    flags: {
      "--config <path>": "Specify your config file.",
      "--root <path>": "Specify your project root folder.",
      "--site <url>": "Specify your project site.",
    },
  };

  // argv = [];
  await cli(cfg, argv);
}

main(process.argv);


```

## 实际应用中的例子

其实把config提出去，就是完全配置的了。代码会非常精简。

index.ts，10行内。

![image](https://github.com/npmstudy/minecat/assets/26357769/22fc5106-a1d1-42ab-aaaa-7ef7bf3e66c2)

config.ts，配置项

以minecat v0.5为例子，目前才60多行

![image](https://github.com/npmstudy/minecat/assets/26357769/d6622964-858c-4e6b-810c-5793c94fe948)

具体的子命令写法

![image](https://github.com/npmstudy/minecat/assets/26357769/7ab8ef33-ffca-4e81-b316-01cd6e4640e4)

在这个文件里，随便堆逻辑好了。



