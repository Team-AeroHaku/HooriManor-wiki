## 大型卷轴

### 功能与机制

大型卷轴用于在墙面以 3×3 格 尺寸展示、记录和分享单个咒术图案，方便制作个人符号备忘墙或向队友传授画法。

副手持有空白大型卷轴并施放「书吏之策略」即可将栈顶图案拓印上去（也可以手持空白卷轴直接右键阿卡夏书架复制其中图案）；挂上墙面后，右键使用紫水晶粉可切换显示笔顺动画，按住 `Ctrl` 键则以颜色渐变展示起笔到收笔的方向。探索地牢、要塞与神庙时获得的「远古卷轴」也属于大型卷轴形态，上面记载着各世界随机笔顺的卓越法术画法。

```hexpattern
{"title":"图案转义与卷轴拓印图案组","ordered":false,"rotatable":true,"patterns":[{"name":"深思","startDir":"SOUTH_EAST","angles":"wdeee","io":"","summary":"转义紧随其后绘制的单个图案，使其作为图案 Iota 直接压入栈顶。","page":"hexcasting:pattern/runtime_escape"},{"name":"考察","startDir":"WEST","angles":"qqqaw","io":"","summary":"在「内省/反思」列表内部也可即时转义下一个图案或 Iota。","page":"hexcasting:pattern/escape"},{"name":"书吏之策略","startDir":"EAST","angles":"deeeee","io":"any →","summary":"弹出栈顶的 Iota 并写入副手所持的核心、结念绳、法术书当前页、卷轴或石板。","page":"hexcasting:pattern/write"},{"name":"编年史家之纯化","startDir":"EAST","angles":"wawqwqwqwqwqw","io":"entity → any","summary":"从指定实体（如地上的物品实体或挂墙卷轴）中读取其保存的 Iota 压入栈顶。","page":"hexcasting:pattern/read/entity"}]}
```

### 配方
