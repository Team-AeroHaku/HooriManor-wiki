## 内省

绘制内省会让这之后绘制的图案不再与操作联系。而在绘制反思后，之前绘制的图案就会作为一个列表加到栈中。

```hexpattern
{"title":"内省","rotatable":true,"patterns":[{"name":"内省","startDir":"WEST","angles":"qqq","io":"","summary":"开启图案列表录制模式：此后绘制的图案不再执行，直到绘制「反思」收尾。"}]}
```

### 嵌套与转义规则

- 绘制「内省」后进入录制状态，后续绘制的图案会依次记入列表而不立即执行，直至绘制对应数量的 [反思](wiki:hexcasting:pattern/close_paren) 结束并将整个图案列表压栈。
- 若在内省期间再次绘制「内省」，嵌套层级会加 1，必须绘制相同次数的「反思」才能返回正常施法状态；批量嵌套可配合 [冥想](wiki:hexcasting:pattern/open_n_parens) 与 [回想](wiki:hexcasting:pattern/close_all_parens)。
- 录制途中画错最后一笔可绘制 [消解](wiki:hexcasting:pattern/undo) 撤销；若需把普通图案或副手数据嵌入列表中，请使用 [考察](wiki:hexcasting:pattern/escape) 或 [插嵌](wiki:hexcasting:pattern/read_into_parens)。

### 属性

- 所属分组：图案转义与元施法图案
- 标准转角序列：`qqq`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
