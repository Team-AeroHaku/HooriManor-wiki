## 减法之馏化

执行减法。

操作如下：
- 若栈顶为两个数，返回其差。
- 若为一个数和一个向量，移除该数并将向量的每个分量与其相减。
- 若为两个向量，将对应分量相减。

栈顶元素或其分量为减数，栈顶往下第二元素或其分量为被减数。

```hexpattern
{"title":"减法之馏化","rotatable":true,"patterns":[{"name":"减法之馏化","startDir":"NORTH_WEST","angles":"wddw","io":"num|vec, num|vec → num|vec","summary":"执行减法。"}]}
```

### 属性

- 所属分组：数学运算与向量图案
- 栈变化：`num|vec, num|vec → num|vec`
- 标准转角序列：`wddw`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
