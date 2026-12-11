## 析取之馏化

取两集合的并集。

操作如下：
- 若栈顶为两个数，那么在两个位组中至少有一个为 1 的位置，所得位组也为 1。
- 若栈顶为两个列表，则创建一个由第一个列表中所有元素和第二个列表独有的元素组成的列表。和加法之馏化有些类似。

```hexpattern
{"title":"析取之馏化","rotatable":true,"patterns":[{"name":"析取之馏化","startDir":"SOUTH_EAST","angles":"waw","io":"(num, num)|(list, list) → num|list","summary":"取两集合的并集。"}]}
```

### 属性

- 所属分组：逻辑与集合运算图案
- 栈变化：`(num, num)|(list, list) → num|list`
- 标准转角序列：`waw`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
