## 骗徒之策略

根据所给数字代码重排栈顶若干元素。

```hexpattern
{"title":"骗徒之策略","rotatable":true,"patterns":[{"name":"骗徒之策略","startDir":"SOUTH_EAST","angles":"qaawdde","io":"many, number → many","summary":"依据康托展开（Lehmer Code）数字编码一次性重排栈顶最多 6 个元素。"}]}
```

### 康托展开（Lehmer Code）重排规则

骗徒之策略从栈顶弹出一个非负整数代码，按 **Lehmer 排列编号** 一次性重新排列其下方至多 6 个元素（设原始栈顶由低到高记作 `a, b, c`）：

- **`0`**：保持顺序不变。
- **`1`**：交换栈顶 2 项，`[a, b] → [b, a]`（等同弄臣之策略）。
- **`2`**：`[a, b, c] → [a, c, b]`。
- **`3`**：`[a, b, c] → [b, c, a]`（将栈顶下第 3 项提到栈顶）。
- **`4`**：`[a, b, c] → [c, a, b]`（将栈顶沉至第 3 位）。
- **`5`**：`[a, b, c] → [c, b, a]`（完全反转栈顶 3 项）。

编号范围为 `0` 到 `6! - 1 = 719`，适合在单步内完成复杂多参数对齐，大幅减少反复使用弄臣与轮换的图案数量。

### 属性

- 所属分组：栈操作图案
- 栈变化：`many, number → many`
- 标准转角序列：`qaawdde`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
