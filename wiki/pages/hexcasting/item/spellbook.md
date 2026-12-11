## 法术书

### 功能与机制

法术书相当于便携的 64 槽位「核心库」，每一页都能独立保存任意类型的 Iota 或整段可执行的咒术图案列表。

在铁砧中可为当前选中页单独命名以方便检索；用法杖展开施法网格时，若副手拿着法术书，直接滚动鼠标滚轮就能实时翻页切换读写目标，大幅提升复杂法术编写与调用效率。单页同样支持与蜜脾合成加封保护，以及通过「清除物品」重置。

```hexpattern
{"title":"Iota 读写与打包图案组","ordered":false,"rotatable":true,"patterns":[{"name":"书吏之精思","startDir":"EAST","angles":"aqqqqq","io":"→ any","summary":"从副手所持的核心、结念绳、法术书当前页或算盘中读取 Iota 并压入栈顶。","page":"hexcasting:pattern/read"},{"name":"书吏之策略","startDir":"EAST","angles":"deeeee","io":"any →","summary":"弹出栈顶的 Iota 并写入副手所持的核心、结念绳、法术书当前页、卷轴或石板。","page":"hexcasting:pattern/write"},{"name":"编年史家之纯化","startDir":"EAST","angles":"wawqwqwqwqwqw","io":"entity → any","summary":"从指定实体（如地上的物品实体或挂墙卷轴）中读取其保存的 Iota 压入栈顶。","page":"hexcasting:pattern/read/entity"},{"name":"编年史家之策略","startDir":"EAST","angles":"wdwewewewewew","io":"entity, any →","summary":"将栈顶 Iota 写入指定的实体（如掉落在地上的核心或挂墙卷轴）。","page":"hexcasting:pattern/write/entity"},{"name":"清除物品","startDir":"EAST","angles":"qdqawwaww","io":"","summary":"清除副手物品中存储的咒术、Iota、媒质以及蜜脾蜡封，将其重置为空白状态。","cost":"约 1 紫水晶粉","page":"hexcasting:pattern/erase"},{"name":"内省","startDir":"WEST","angles":"qqq","io":"","summary":"开启图案列表录制模式：此后绘制的图案不再执行，直到绘制「反思」收尾。","page":"hexcasting:pattern/open_paren"},{"name":"反思","startDir":"EAST","angles":"eee","io":"","summary":"结束「内省」录制模式，将期间绘制的所有图案打包为一个列表 Iota 压入栈顶。","page":"hexcasting:pattern/close_paren"},{"name":"赫尔墨斯之策略","startDir":"SOUTH_EAST","angles":"deaqq","io":"evaluatable → many","summary":"弹出栈顶的图案或咒术列表并立即执行其中的操作。","page":"hexcasting:pattern/eval"}]}
```

![咒法学：法杖施法、栈（LIFO）与媒质消耗流程图](../../../assets/images/hexcasting/casting_stack_flow.png)

> 法术存储道具，一共有64页，每页可存储一个独立的iota，通过铁砧可以对每一页单独命名。
>
> 手持法术书潜行或者在使用法杖时滚动鼠标滚轮即可在不同页面切换，法术书可通过与蜜脾合成用来防止 书吏之策略 修改此页的内容。
>
> 使用 书吏之策略 存入iota，使用 书吏之精思 读取此页iota，使用 清除物品 可清除此页iota并且去除蜜脾影响。

来源：[法术书 (Spellbook) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599701.html)

### 配方

### 附注

[法术书 (Spellbook) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599701.html)；MC百科编辑者；[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)。
