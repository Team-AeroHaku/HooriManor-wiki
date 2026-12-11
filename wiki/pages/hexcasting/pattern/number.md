## 数字字面量

没有绘制数字的简单方法，这点挺烦人的。自然屈尊为我们创造的方法如下。

首先，绘制左页两图案中的一种，默认数值为 0。然后，每一画的方向会以对应方式修改该数值。
- 前方：加 1
- 左前方：加 5
- 右前方：加 10
- 左后方：乘 2
- 右后方：除以 2
顺时针绘制，也即左页右图，会在绘制完成后取相反数（如左图逆时针绘制则不取）。

绘制完成后会返回对应数。

```hexpattern
{"title":"数字字面量","rotatable":true,"patterns":[{"name":"数字字面量","startDir":"SOUTH_EAST","angles":"aqaa","io":"→ number","summary":"以正/负双前缀起笔，不松手按后续每画转向修改初始为 0 的计数器以构造任意数值。"}]}
```

### 绘制与数值运算规则

《咒法学》没有为每个数字单独设置固定图案，而是通过**「正/负前缀 + 连续折线运算」**实时构造任意实数：

1. **绘制前缀（初始计数器 = 0）**：先绘制下方两种菱形前缀之一，**绘制完成后不要松手**。
   - **逆时针前缀（正数）**：`SOUTH_EAST` 起笔，`aqaa`，收笔时直接返回计数器数值。
   - **顺时针前缀（负数）**：`NORTH_EAST` 起笔，`dedd`，收笔时对计数器结果**取相反数**后再压栈。

```hexpattern
{"title":"正 / 负双前缀变种","ordered":false,"rotatable":true,"patterns":[{"name":"正数前缀（逆时针）","startDir":"SOUTH_EAST","angles":"aqaa","io":"→ +num","summary":"初始计数器为 0，收笔后直接返回正数结果。"},{"name":"负数前缀（顺时针）","startDir":"NORTH_EAST","angles":"dedd","io":"→ -num","summary":"初始计数器为 0，收笔后将计数器数值取相反数返回。"}]}
```

2. **续画转角运算（相对上一笔的方向）**：紧接前缀继续一笔连画，每新增一段线段都会按其相对上一笔的转向修改计数器：
   - **向前（`w`）**：`+ 1`
   - **向左前（`q`）**：`+ 5`
   - **向右前（`e`）**：`+ 10`
   - **向左后（`a`）**：`× 2`
   - **向右后（`d`）**：`÷ 2`

### 官方运算示例

```hexpattern
{"title":"数字字面量运算示例","ordered":false,"rotatable":true,"patterns":[{"name":"示例一：10","startDir":"SOUTH_EAST","angles":"aqaae","io":"→ 10","summary":"正数前缀 aqaa 后向右前折一笔（e：+10），结果为 10。"},{"name":"示例二：7","startDir":"SOUTH_WEST","angles":"aqaaqww","io":"→ 7","summary":"正数前缀后依次左前（+5）、向前（+1）、向前（+1），即 5 + 1 + 1 = 7。"},{"name":"示例三：-32","startDir":"NORTH_EAST","angles":"deddwqea","io":"→ -32","summary":"负数前缀后依次 +1、+5、+10、×2 得到 32，收笔取反返回 -32。"},{"name":"示例四：4.5","startDir":"SOUTH_EAST","angles":"aqaaqdww","io":"→ 4.5","summary":"正数前缀后依次 +5、÷2、+1、+1，即 5 ÷ 2 + 1 + 1 = 4.5。"}]}
```

在需要频繁微调复杂小数时，配合 [算盘](wiki:hexcasting:item/abacus) 与 [书吏之精思](wiki:hexcasting:pattern/read) 读取数值会更快捷；但在编写可复用咒术列表或法术环石板时，直接手绘数字字面量最为稳妥。

### 属性

- 所属分组：数学运算与向量图案
- 栈变化：`→ number`
- 类型：动态构型图案（按前缀与后续折线决定最终效果）

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
