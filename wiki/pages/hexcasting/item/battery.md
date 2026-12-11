## 媒质之瓶

### 功能与机制

媒质之瓶将固态紫水晶转化为可按小数精确计费的液态媒质储罐，放在物品栏中即可优先为法杖施法供电，彻底杜绝施放微耗法术时整颗消耗紫水晶的浪费。

制作时的掉落物堆叠总量决定瓶子的最大容量上限（建议一次性投入整组充能紫水晶以获得 640 粉上限）；耗尽后只需副手持瓶并对地上的紫水晶掉落物施放「重新充能」即可反复补满。

```hexpattern
{"title":"重新充能","rotatable":true,"patterns":[{"name":"重新充能","startDir":"NORTH_WEST","angles":"qqqqqwaeaeaeaeaea","io":"entity →","summary":"副手持媒质之瓶、缀品或造物，吸收栈顶地上紫水晶实体的媒质为其重新充能。","cost":"约 1 紫水晶碎片","page":"hexcasting:pattern/recharge"}]}
```

```hexpattern
{"title":"定位地上媒质并重新充能","ordered":true,"rotatable":true,"patterns":[{"name":"意识之精思","startDir":"NORTH_EAST","angles":"qaq","io":"→ entity | null","summary":"将代表施法者自身的实体 Iota 压入栈顶。","page":"hexcasting:pattern/get_caster"},{"name":"指南针之纯化","startDir":"EAST","angles":"aa","io":"entity → vector","summary":"将栈顶实体转换为其眼部坐标向量。","page":"hexcasting:pattern/entity_pos/eye"},{"name":"意识之精思","startDir":"NORTH_EAST","angles":"qaq","io":"→ entity | null","summary":"将代表施法者自身的实体 Iota 压入栈顶。","page":"hexcasting:pattern/get_caster"},{"name":"照准仪之纯化","startDir":"EAST","angles":"wa","io":"entity → vector","summary":"将栈顶实体转换为其当前视线方向的单位向量。","page":"hexcasting:pattern/get_entity_look"},{"name":"侦查员之馏化","startDir":"EAST","angles":"weaqa","io":"vector, vector → entity | null","summary":"输入起点与方向向量，返回视线命中的第一个实体。","cost":"微耗媒质","page":"hexcasting:pattern/raycast/entity"},{"name":"重新充能","startDir":"NORTH_WEST","angles":"qqqqqwaeaeaeaeaea","io":"entity →","summary":"副手持媒质之瓶、缀品或造物，吸收栈顶地上紫水晶实体的媒质为其重新充能。","cost":"约 1 紫水晶碎片","page":"hexcasting:pattern/recharge"}]}
```

![咒法学：法杖施法、栈（LIFO）与媒质消耗流程图](../../../assets/images/hexcasting/casting_stack_flow.png)

> 媒质之瓶是封装媒质的玻璃瓶，是能有效节省施法消耗的道具之一。
>
> 想要制作媒质之瓶，玩家需要先找到制作试剂瓶之远古卷轴，然后将用于充能的媒质（紫水晶类物品）丢在地上以实体（掉落物）的形式存在。
>
> 手持空玻璃瓶，对着媒质实体使用 意识之精思➡指南针之纯化➡意识之精思➡照准仪之纯化➡侦察员之馏化➡制作试剂瓶 法术即可制作媒质之瓶。
>
> 媒质之瓶的大小取决于制作媒质之瓶时所丢出的媒质实体的媒质含量，未充满媒质的媒质之瓶可用 重新充能 法术进行媒质补充。
>
> 生存模式下能制作的媒质之瓶最大容量为640个紫水晶粉（一组充能紫水晶），媒质之瓶一经制作则无法变回玻璃瓶（即使消耗完里面的媒质）。
>
> 媒质之瓶可以消耗含有小数的紫水晶粉数，因此可以节省不必要的消耗。

来源：[媒质之瓶 (Phial of Media) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599705.html)

### 配方

### 附注

[媒质之瓶 (Phial of Media) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599705.html)；MC百科编辑者；[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)。
