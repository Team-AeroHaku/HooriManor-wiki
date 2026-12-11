## 向量之精思，X 轴

左图（逆时针绘制）返回 (1, 0, 0)；右图（顺时针绘制）返回 (-1, 0, 0)。

```hexpattern
{"title":"向量之精思，X 轴","rotatable":true,"patterns":[{"name":"向量之精思，X 轴","startDir":"NORTH_WEST","angles":"qqqqqea","io":"→ vector","summary":"逆时针绘制压入 (1, 0, 0)，顺时针绘制压入 (-1, 0, 0)。"}]}
```

### 正 / 负方向双变种

同一组六边形绕行图案按**逆时针**或**顺时针**绘制会分别返回 X 轴正负单位向量：

```hexpattern
{"title":"X 轴正负单位向量","ordered":false,"rotatable":true,"patterns":[{"name":"正向 +X (1, 0, 0)","startDir":"NORTH_WEST","angles":"qqqqqea","io":"→ (1, 0, 0)","summary":"逆时针绘制：压入指向正东方向的单位向量 (1, 0, 0)。"},{"name":"负向 -X (-1, 0, 0)","startDir":"NORTH_EAST","angles":"eeeeeqa","io":"→ (-1, 0, 0)","summary":"顺时针绘制：压入指向正西方向的单位向量 (-1, 0, 0)。"}]}
```

### 属性

- 所属分组：常量与类型判定图案
- 栈变化：`→ vector`
- 标准转角序列：`qqqqqea`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
