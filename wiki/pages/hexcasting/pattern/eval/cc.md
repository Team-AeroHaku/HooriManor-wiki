## 伊里斯之策略

此图案和赫尔墨斯之策略类似，也能运行可运行 iota，但会在开始之前将一独特的“跳转” iota 压入栈中。

当执行至“跳转” iota 时，法术会直接跳至可运行 iota 的尾部，略过剩余的所有操作。

当然因为已经有了卡戎之策略，这种性质难免显得有些冗余。不过它能以可控方式退出多层嵌套调用的赫尔墨斯之策略，而卡戎之策略只能退出一层。

“跳转”iota 甚至会在所有策略都执行完毕后还留在栈上……真是细思恐极。

```hexpattern
{"title":"伊里斯之策略","rotatable":true,"patterns":[{"name":"伊里斯之策略","startDir":"NORTH_WEST","angles":"qwaqde","io":"evaluatable → many","summary":"此图案和赫尔墨斯之策略类似，也能运行可运行 iota，但会在开始之前将一独特的“跳转” iota 压入栈中。"}]}
```

### 属性

- 所属分组：图案转义与元施法图案
- 栈变化：`evaluatable → many`
- 标准转角序列：`qwaqde`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
