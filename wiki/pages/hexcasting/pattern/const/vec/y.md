## 向量之精思，Y 轴

左图（逆时针绘制）返回 (0, 1, 0)；右图（顺时针绘制）返回 (0, -1, 0)。

```hexpattern
{"title":"向量之精思，Y 轴","rotatable":true,"patterns":[{"name":"向量之精思，Y 轴","startDir":"NORTH_WEST","angles":"qqqqqew","io":"→ vector","summary":"逆时针绘制压入 (0, 1, 0)，顺时针绘制压入 (0, -1, 0)。"}]}
```

### 正 / 负方向双变种

同一组六边形绕行图案按**逆时针**或**顺时针**绘制会分别返回 Y 轴正负单位向量：

```hexpattern
{"title":"Y 轴正负单位向量","ordered":false,"rotatable":true,"patterns":[{"name":"正向 +Y (0, 1, 0)","startDir":"NORTH_WEST","angles":"qqqqqew","io":"→ (0, 1, 0)","summary":"逆时针绘制：压入竖直向上的单位向量 (0, 1, 0)。"},{"name":"负向 -Y (0, -1, 0)","startDir":"NORTH_EAST","angles":"eeeeeqw","io":"→ (0, -1, 0)","summary":"顺时针绘制：压入竖直向下的单位向量 (0, -1, 0)。"}]}
```

### 属性

- 所属分组：常量与类型判定图案
- 栈变化：`→ vector`
- 标准转角序列：`qqqqqew`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
