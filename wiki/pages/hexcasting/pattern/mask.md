## 簿记员之策略

一组无限个根据凹槽和横线的顺序来移除或保留栈中元素的操作。

假如从左到右绘制书吏之策略，此操作操控的 iota 个数由其横向长度决定。从靠近栈底的位置开始往栈顶计入，一条横线代表保留该处元素，一个凹槽代表移除该处元素。

如果栈从靠近栈底处起形如 0, 1, 2 ，绘制左页例图一，则栈变为 1；例图二会将栈变为 0；例图三会将栈变为 0, 2（栈底方向的 0 不受影响）。

```hexpattern
{"title":"簿记员之策略","rotatable":true,"patterns":[{"name":"簿记员之策略","startDir":"SOUTH_EAST","angles":"aeea","io":"many → many","summary":"以横线（保留）与凹槽（丢弃）组成的动态波形图案，按跨度批量筛选栈顶元素。"}]}
```

### 动态波浪掩码绘制规则

簿记员之策略并非单一图案，而是由**水平横线（保留）**与 **V 形凹槽（移除）** 自由拼接而成的无限族图案：

- 沿任意主轴从起点向终点连续绘制，**水平跨度的格数**决定本次操作覆盖栈顶的多少个元素（从靠近栈底的一端依次对应到栈顶）。
- **平直横段（`-`）**：保留对应位置的 Iota。
- **向下折出的 V 形凹槽（`v`）**：弹出并丢弃对应位置的 Iota。

### 常见变种与堆栈变化示例

假设当前栈从低到高为 `[0, 1, 2]`（`2` 在栈顶）：

```hexpattern
{"title":"簿记员之策略常见变种","ordered":false,"rotatable":true,"patterns":[{"name":"初学者之策略 (v)","startDir":"EAST","angles":"a","io":"any →","summary":"仅 1 个凹槽：移除栈顶 1 个元素，[0, 1, 2] → [0, 1]。"},{"name":"变种：v-v","startDir":"SOUTH_EAST","angles":"aeea","io":"a, b, c → b","summary":"丢弃第 1、3 项而保留中间项：[0, 1, 2] → [1]。"},{"name":"变种：-vv","startDir":"EAST","angles":"eada","io":"a, b, c → a","summary":"保留较深一项、丢弃栈顶两项：[0, 1, 2] → [0]。"},{"name":"变种：v-","startDir":"SOUTH_EAST","angles":"ae","io":"a, b → b","summary":"仅作用于栈顶 2 项（丢弃次顶、保留栈顶）：[0, 1, 2] → [0, 2]。"}]}
```

### 属性

- 所属分组：栈操作图案
- 栈变化：`many → many`
- 类型：动态构型图案（按前缀与后续折线决定最终效果）

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
