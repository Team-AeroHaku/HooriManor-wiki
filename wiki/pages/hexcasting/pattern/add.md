## 加法之馏化

执行加法。

操作如下：
- 若栈顶为两个数，返回其和。
- 若为一个数和一个向量，移除该数并将向量的每个分量与其相加。
- 若为两个向量，将对应分量相加（也即 (1, 2, 3) + (0, 4, -1) = (1, 6, 2)）。

```hexpattern
{"title":"加法之馏化","rotatable":true,"patterns":[{"name":"加法之馏化","startDir":"NORTH_EAST","angles":"waaw","io":"num|vec, num|vec → num|vec","summary":"执行加法。"}]}
```

### 属性

- 所属分组：数学运算与向量图案
- 栈变化：`num|vec, num|vec → num|vec`
- 标准转角序列：`waaw`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
