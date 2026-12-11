## 杂件

### 功能与机制

杂件是基础级便携施法物品，可封装一段咒术图案列表并内置一次性媒质储库，手持右键即可一键触发其中法术。

制作时需副手持空白杂件，栈中提供目标图案列表与地上的紫水晶掉落物实体，再施放「制作杂件」（约消耗 1 颗充能紫水晶）。杂件不可再次充能，内部媒质耗尽后会直接破碎消失，适合制作消耗型一次性魔法道具或赠与队友试用。

```hexpattern
{"title":"制作杂件","rotatable":true,"patterns":[{"name":"制作杂件","startDir":"EAST","angles":"waqqqqq","io":"entity, list →","summary":"副手持空白杂件，消耗栈顶图案列表与地上紫水晶实体，封装为一次性便携杂件。","cost":"约 1 充能紫水晶","page":"hexcasting:pattern/craft/cypher"}]}
```

```hexpattern
{"title":"施法物品制作与维护图案组","ordered":false,"rotatable":true,"patterns":[{"name":"制作杂件","startDir":"EAST","angles":"waqqqqq","io":"entity, list →","summary":"副手持空白杂件，消耗栈顶图案列表与地上紫水晶实体，封装为一次性便携杂件。","cost":"约 1 充能紫水晶","page":"hexcasting:pattern/craft/cypher"},{"name":"制作缀品","startDir":"EAST","angles":"wwaqqqqqeaqeaeqqqeaeq","io":"entity, list →","summary":"副手持空白缀品，消耗栈顶图案列表与地上紫水晶实体，封装为可充能缀品。","cost":"约 5 充能紫水晶","page":"hexcasting:pattern/craft/trinket"},{"name":"制作造物","startDir":"EAST","angles":"wwaqqqqqeawqwqwqwqwqwwqqeadaeqqeqqeadaeqq","io":"entity, list →","summary":"副手持空白造物，消耗栈顶图案列表与地上紫水晶实体，封装为可调用背包媒质的造物。","cost":"约 10 充能紫水晶","page":"hexcasting:pattern/craft/artifact"},{"name":"重新充能","startDir":"NORTH_WEST","angles":"qqqqqwaeaeaeaeaea","io":"entity →","summary":"副手持媒质之瓶、缀品或造物，吸收栈顶地上紫水晶实体的媒质为其重新充能。","cost":"约 1 紫水晶碎片","page":"hexcasting:pattern/recharge"},{"name":"清除物品","startDir":"EAST","angles":"qdqawwaww","io":"","summary":"清除副手物品中存储的咒术、Iota、媒质以及蜜脾蜡封，将其重置为空白状态。","cost":"约 1 紫水晶粉","page":"hexcasting:pattern/erase"},{"name":"施法者之魅力","startDir":"WEST","angles":"dwaawedwewdwe","io":"","summary":"切换副手所持杂件、缀品、造物、核心或法术书的外观造型变种。","cost":"微耗媒质","page":"hexcasting:pattern/cycle_variant"}]}
```

![咒法学：法杖施法、栈（LIFO）与媒质消耗流程图](../../../assets/images/hexcasting/casting_stack_flow.png)

### 配方
