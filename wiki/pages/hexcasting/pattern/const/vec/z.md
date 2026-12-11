## 向量之精思，Z 轴

左图（逆时针绘制）返回 (0, 0, 1)；右图（顺时针绘制）返回 (0, 0, -1)。

```hexpattern
{"title":"向量之精思，Z 轴","rotatable":true,"patterns":[{"name":"向量之精思，Z 轴","startDir":"NORTH_WEST","angles":"qqqqqed","io":"→ vector","summary":"逆时针绘制压入 (0, 0, 1)，顺时针绘制压入 (0, 0, -1)。"}]}
```

### 正 / 负方向双变种

同一组六边形绕行图案按**逆时针**或**顺时针**绘制会分别返回 Z 轴正负单位向量：

```hexpattern
{"title":"Z 轴正负单位向量","ordered":false,"rotatable":true,"patterns":[{"name":"正向 +Z (0, 0, 1)","startDir":"NORTH_WEST","angles":"qqqqqed","io":"→ (0, 0, 1)","summary":"逆时针绘制：压入指向正南方向的单位向量 (0, 0, 1)。"},{"name":"负向 -Z (0, 0, -1)","startDir":"NORTH_EAST","angles":"eeeeeqd","io":"→ (0, 0, -1)","summary":"顺时针绘制：压入指向正北方向的单位向量 (0, 0, -1)。"}]}
```

### 属性

- 所属分组：常量与类型判定图案
- 栈变化：`→ vector`
- 标准转角序列：`qqqqqed`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
