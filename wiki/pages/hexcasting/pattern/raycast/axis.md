## 建筑师之馏化

与弓箭手之馏化类似，但会返回如下问题的答案：我看着的是方块的哪一面？消耗极少量媒质。

更确切地说，它会返回所看面的法向量，也即垂直于该面的单位向量。
- 如果我看着地面，它会返回 (0, 1, 0)。
- 如果我看着某方块面向南方的侧面，它会返回 (0, 0, 1)。

```hexpattern
{"title":"建筑师之馏化","rotatable":true,"patterns":[{"name":"建筑师之馏化","startDir":"EAST","angles":"weddwaa","io":"vector, vector → vector | null","summary":"输入起点与方向向量，返回视线命中方块表面的单位法向量。","cost":"微耗媒质"}]}
```

### 属性

- 所属分组：基础感知与射线图案
- 栈变化：`vector, vector → vector | null`
- 媒质消耗：微耗媒质
- 标准转角序列：`weddwaa`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
