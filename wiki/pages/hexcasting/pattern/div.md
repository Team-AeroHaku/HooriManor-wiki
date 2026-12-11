## 除法之馏化

执行除法或叉积。

操作如下：
- 若栈顶为两个数，返回其商。
- 若为一个数和一个向量，移除该数并将向量的每个分量与其相除。
- 若为两个向量，计算其叉积。

第一第二种情况下，栈顶元素或其分量为除数，栈顶往下第二元素或其分量为被除数。

警告：绝对不可除以零！

```hexpattern
{"title":"除法之馏化","rotatable":true,"patterns":[{"name":"除法之馏化","startDir":"NORTH_EAST","angles":"wdedw","io":"num|vec, num|vec → num|vec","summary":"执行除法或叉积。"}]}
```

### 属性

- 所属分组：数学运算与向量图案
- 栈变化：`num|vec, num|vec → num|vec`
- 标准转角序列：`wdedw`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
