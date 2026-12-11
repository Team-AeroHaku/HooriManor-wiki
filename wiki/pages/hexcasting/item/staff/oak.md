## 橡木法杖

### 功能与机制

橡木法杖是《咒法学》的核心施法工具，手持右键可展开六边形媒质点阵并在网格中拖拽连线绘制图案执行咒术。

每绘制完一个有效图案都会立即操作后进先出（LIFO）的数据栈或施放法术；图案严格要求**起笔位置与笔画顺序**，但整体可按 60° 任意旋转绘制而不改变功用。按下 `Esc` 可保留当前栈与网格状态以便分段施法，按住潜行键再次右键则会清空网格重新开始。常规施法影响半径约为 32 格；副手持有探知透镜或饮用明晰药水时可缩小点距、容纳更复杂的连续图案。施法时自动从背包或媒质之瓶扣除紫水晶类媒质。

```hexpattern
{"title":"意识之精思","rotatable":true,"patterns":[{"name":"意识之精思","startDir":"NORTH_EAST","angles":"qaq","io":"→ entity | null","summary":"将代表施法者自身的实体 Iota 压入栈顶。","page":"hexcasting:pattern/get_caster"}]}
```

```hexpattern
{"title":"射线追踪曼怛罗","ordered":true,"rotatable":true,"patterns":[{"name":"意识之精思","startDir":"NORTH_EAST","angles":"qaq","io":"→ entity | null","summary":"将代表施法者自身的实体 Iota 压入栈顶。","page":"hexcasting:pattern/get_caster"},{"name":"指南针之纯化","startDir":"EAST","angles":"aa","io":"entity → vector","summary":"将栈顶实体转换为其眼部坐标向量。","page":"hexcasting:pattern/entity_pos/eye"},{"name":"意识之精思","startDir":"NORTH_EAST","angles":"qaq","io":"→ entity | null","summary":"将代表施法者自身的实体 Iota 压入栈顶。","page":"hexcasting:pattern/get_caster"},{"name":"照准仪之纯化","startDir":"EAST","angles":"wa","io":"entity → vector","summary":"将栈顶实体转换为其当前视线方向的单位向量。","page":"hexcasting:pattern/get_entity_look"},{"name":"弓箭手之馏化","startDir":"EAST","angles":"wqaawdd","io":"vector, vector → vector | null","summary":"输入起点与方向向量，返回视线命中的第一个方块坐标；未命中则返回 Null。","cost":"微耗媒质","page":"hexcasting:pattern/raycast"}]}
```

![咒法学：法杖施法、栈（LIFO）与媒质消耗流程图](../../../../assets/images/hexcasting/casting_stack_flow.png)

> 法杖是咒法学模组中最重要的道具之一，通过使用法杖绘制图案来进行施法等操作，由不同材料所做成的法杖仅有外观差别，并无实际差距。

来源：[法杖 (Staff) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599686.html)

### 配方

### 附注

[法杖 (Staff) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599686.html)；MC百科编辑者；[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)。
