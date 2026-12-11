## 结念绳

### 功能与机制

结念绳是前期造价低廉的一次性 Iota 存储道具，适合在制作昂贵的核心或法术书之前暂存常用坐标、向量或简短咒术。

写入内容后物品图标会结出对应 Iota 类型的彩色绳结，且无法再次覆写或清除；如果其中保存的实体已死亡或消失，读取时将压入 `Null`。

```hexpattern
{"title":"结念绳读写图案组","ordered":false,"rotatable":true,"patterns":[{"name":"书吏之策略","startDir":"EAST","angles":"deeeee","io":"any →","summary":"弹出栈顶的 Iota 并写入副手所持的核心、结念绳、法术书当前页、卷轴或石板。","page":"hexcasting:pattern/write"},{"name":"书吏之精思","startDir":"EAST","angles":"aqqqqq","io":"→ any","summary":"从副手所持的核心、结念绳、法术书当前页或算盘中读取 Iota 并压入栈顶。","page":"hexcasting:pattern/read"}]}
```

> 结念绳通过使用线和紫水晶粉合成获取，用于作为一种比较便宜的存储iota的方式。
>
> 在副手持有结念绳的情况下使用 书吏之策略 即可移除栈顶iota，并将其存储至结念绳。副手持有存有iota的结念绳使用 书吏之精思 即可读取其中的iota。
>
> 存有iota的结念绳纹理上会出现一个绳结，绳结的颜色取决于其中存储的iota的类型。
>
> 结念绳一旦存入iota便无法再清除或覆写，所以在存储iota时要谨慎对待。

来源：[结念绳 - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599699.html)

### 配方

### 附注

[结念绳 - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599699.html)；MC百科编辑者；[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)。
