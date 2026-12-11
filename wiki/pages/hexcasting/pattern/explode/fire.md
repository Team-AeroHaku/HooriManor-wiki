## 火球

移除栈顶的数和向量，并在所给位置产生一次强度为所给数的带火焰的爆炸。

消耗 1 个紫水晶粉，每加一级强度多消耗 3 个紫水晶粉。就和爆炸一模一样，除了带点火。

```hexpattern
{"title":"火球","rotatable":true,"patterns":[{"name":"火球","startDir":"EAST","angles":"ddwddwdd","io":"vector, number →","summary":"移除栈顶的数和向量，并在所给位置产生一次强度为所给数的带火焰的爆炸。","cost":"1 + 3×强度 紫水晶粉"}]}
```

### 属性

- 所属分组：基础法术
- 栈变化：`vector, number →`
- 媒质消耗：1 + 3×强度 紫水晶粉
- 标准转角序列：`ddwddwdd`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
