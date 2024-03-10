minecat项目vitest的一些技巧和注意事项

## console.log

示例

```
describe("lib", () => {
  it("should call conosle.log 1 time when call printHelp", () => {
    const spy = vi.spyOn(console, "log");

    printHelp({
      commandName: "minecat sync",
      usage: "[...flags]",
      tables: {
        Flags: [["--help (-h)", "See all available flags."]],
      },
      description: `Generates TypeScript types for all Minecat modules.`,
    });
    // expect("lib").toBe("lib");
    // console.dir("2323");
    expect(spy).toHaveBeenCalled();
  });
});
```

确定expect(spy).toHaveBeenCalled() 就知道console.log是否被调用


## 关于 spy 的使用


主要把某些方法给替换了。

比如process.cwd() 和 os.homedir() 会被替换。
不然测试目录的时候会比较恶心


```
const spy = vi
  .spyOn(process, "cwd")
  .mockReturnValue(join(import.meta.url, "../../.."));

const spy2 = vi
  .spyOn(os, "homedir")
  .mockReturnValue(join(import.meta.url, "__mocks__"));

const spy3 = vi.spyOn(console, "log");

...

vi.restoreAllMocks();

```

## 警惕spy的副作用

建议每个test case完成后，写一下vi.restoreAllMocks();

```
vi.restoreAllMocks();
```

偷懒的话，也可以afterEach里做。

## 关于timeout

vitest 1.3之前

```
 it(
    "should cli()",
    async () => {
      

      await init(cmd);

    
    },
    { timeout: 100000 }
  );
```

vitest 1.3之后

```
 it(
    "should cli()",,
    { timeout: 100000 }
    async () => {
      

      await init(cmd);

    
    }
  );
```

后面更新vitest版本的时候需要注意。

## 解耦

```js

✅good
export async function add(cmd) {
  const moduleName =
    cmd.input["_"].length !== 0 ? cmd.input["_"][0] : "yourmodule";

  const proj_type = getProjectType();

  const { response, pkgHome } = await getPrompts(proj_type, moduleName);
}


❌bad
export async function add(cmd) {
  const moduleName =
    cmd.input["_"].length !== 0 ? cmd.input["_"][0] : "yourmodule";

  const { response, pkgHome } = await getPrompts(moduleName);
}

```

将proj_type隐藏到getPrompts不是一种好办法，不好测试，可读性也较差。

这点在[vitest mocking pitfalls](https://vitest.dev/guide/mocking.html#mocking-pitfalls)里有讲解，里面推荐用di（依赖注入，也可以理解为ioc），其实不需要，这样组合也是ok的。




