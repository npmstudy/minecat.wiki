


## github action的权限

![image](https://github.com/npmstudy/minecat/assets/26357769/c864ca57-a79a-4635-9405-a833f67b3a25)



## npm token配置

![image](https://github.com/npmstudy/minecat/assets/26357769/8a4b2bbc-a5c1-490e-8b88-725e54a561d7)


![image](https://github.com/npmstudy/minecat/assets/26357769/d68dfbc2-e911-45a6-a77e-750c543bc0fd)


## release.yml

```

        env:
          NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

![image](https://github.com/npmstudy/minecat/assets/26357769/811bce52-0648-4ab0-bcec-79da6addf2ff)


据说还有一种做法，参考https://twitter.com/LinkLin1987/status/1763425102857990176

```
env:
  NPM_TOKEN: ${{ secrets.NPM_TOKEN }}
```

我没有实验成功。待测试。
