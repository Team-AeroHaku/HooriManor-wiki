## 托特之策略

移除栈中的可运行 iota 和一个列表，然后对列表中的每个元素运行所给的可运行 iota。

更确切地说，对于列表中的每个元素，它将：
- 创建一个新栈，其中包括当前栈中的所有元素和后一列表中的一个元素。
- 施放可运行 iota。
- 将该栈中剩余的所有元素存进一个列表。
在所有元素都运行一遍后，将该列表压入原本的栈中。

也难怪精通此操作的人都疯了。

```hexpattern
{"title":"托特之策略","rotatable":true,"patterns":[{"name":"托特之策略","startDir":"EAST","angles":"waaddw","io":"many, list, evaluatable → list","summary":"遍历列表对每个元素在独立栈副本中运行可运行 Iota 并收集结果，支持多尾段变种。"}]}
```

### 执行机制与多参数变种

托特之策略用于对列表中的每个元素批量执行同一段咒术列表（或单个图案），并将所有迭代残留结果汇总为一个新列表压回原栈：

1. 从栈中依次弹出目标列表与可运行 Iota（咒术列表/图案）。
2. 对列表中的**每一个元素**，都会克隆一份独立的子栈（包含原本的其余元素，并在顶部压入当前列表元素），然后执行可运行 Iota。
3. 单次迭代结束后，该子栈中剩余的所有元素都会被顺序收集到总输出列表中；全部元素执行完毕后，将汇总列表压回主栈。
4. 例如：主栈有数值 `5`、列表 `[1, 2, 3]` 与「加法之馏化」图案，执行单列表托特之策略后，主栈会清空并压入结果列表 `[6, 7, 8]`。

### 多列表变种（0.12.0 延伸尾段）

在基础画法 `waaddw` 末尾按 `da` / `ad` 规律继续延伸锯齿尾段，可让托特之策略按多阶变种形态执行；迭代中途若执行 [卡戎之策略](wiki:hexcasting:pattern/halt) 会立即跳出当前循环并直接返回已收集的结果列表。

```hexpattern
{"title":"托特之策略多变种画法","ordered":false,"rotatable":true,"patterns":[{"name":"托特之策略：1 阶","startDir":"EAST","angles":"waaddw","io":"many, list, eval → list","summary":"基础单列表遍历形态。"},{"name":"托特之策略：2 阶","startDir":"EAST","angles":"waaddwda","io":"many, list, eval → list","summary":"带 1 节延伸尾段的进阶形态。"},{"name":"托特之策略：3 阶","startDir":"EAST","angles":"waaddwdaad","io":"many, list, eval → list","summary":"带 2 节延伸尾段的进阶形态。"}]}
```

### 属性

- 所属分组：图案转义与元施法图案
- 栈变化：`many, list, evaluatable → list`
- 标准转角序列：`waaddw`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
