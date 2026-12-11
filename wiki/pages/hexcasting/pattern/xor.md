## 互斥之馏化

取两集合中每个集合独有的元素集合。

操作如下：
- 若栈顶为两个数，那么只有在两个位组中仅一个为 1 的位置，所得位组为 1。
- 若栈顶为两个列表，则创建一个在两个列表中仅出现一次的元素组成的列表。

```hexpattern
{"title":"互斥之馏化","rotatable":true,"patterns":[{"name":"互斥之馏化","startDir":"NORTH_WEST","angles":"dwa","io":"(num, num)|(list, list) → num|list","summary":"取两集合中每个集合独有的元素集合。"}]}
```

### 属性

- 所属分组：逻辑与集合运算图案
- 栈变化：`(num, num)|(list, list) → num|list`
- 标准转角序列：`dwa`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
