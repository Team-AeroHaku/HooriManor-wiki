## 乘方之馏化

执行乘方或向量射影。

若栈顶为两个数，返回两数的幂。
- 若为一个数和一个向量，移除该数并计算向量的每个分量与该数的幂。
- 若为两个向量，计算栈顶往下第二向量对栈顶向量的向量射影。

第一第二种情况下，栈顶元素或其分量为指数，栈顶往下第二元素或其分量为底数。

```hexpattern
{"title":"乘方之馏化","rotatable":true,"patterns":[{"name":"乘方之馏化","startDir":"NORTH_WEST","angles":"wedew","io":"num|vec, num|vec → num|vec","summary":"执行乘方或向量射影。"}]}
```

### 属性

- 所属分组：数学运算与向量图案
- 栈变化：`num|vec, num|vec → num|vec`
- 标准转角序列：`wedew`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
