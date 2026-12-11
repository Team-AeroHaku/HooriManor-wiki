## 弓箭手之馏化

将两个向量组合（分别表示位置和方向）并返回如下问题的答案：若我站在该位置并看向该方向，我会看到什么方块？消耗极少量媒质。

如果视线并未击中任何事物，所提供的向量会变为 Null。

有一套常用的图案序列（常称“射线追踪曼怛罗”），由意识之精思、指南针之纯化、意识之精思、照准仪之纯化、弓箭手之馏化组成。依次绘制就能返回我所看的方块的位置向量。

```hexpattern
{"title":"弓箭手之馏化","rotatable":true,"patterns":[{"name":"弓箭手之馏化","startDir":"EAST","angles":"wqaawdd","io":"vector, vector → vector | null","summary":"输入起点与方向向量，返回视线命中的第一个方块坐标；未命中则返回 Null。","cost":"微耗媒质"}]}
```

### 属性

- 所属分组：基础感知与射线图案
- 栈变化：`vector, vector → vector | null`
- 媒质消耗：微耗媒质
- 标准转角序列：`wqaawdd`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
