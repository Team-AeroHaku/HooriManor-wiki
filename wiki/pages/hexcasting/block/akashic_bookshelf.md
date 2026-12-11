## 阿卡夏书架

### 功能与机制

每个阿卡夏书架负责保存阿卡夏图书馆中一条「图案 → Iota」映射记录，必须直接或经由阿卡夏桥接块与阿卡夏记录联通才能参与读写。

书架会直接显现所绑定的索引图案，方便人工检索或拓印至空白卷轴，也可配合红石比较器检测存储的 Iota 类型。

```hexpattern
{"title":"阿卡夏图书馆读写图案组","ordered":false,"rotatable":true,"patterns":[{"name":"阿卡夏之馏化","startDir":"WEST","angles":"qqqwqqqqqaq","io":"vector, pattern → any","summary":"输入阿卡夏记录坐标与键图案，跨距离无限制读取对应阿卡夏书架中保存的 Iota。","cost":"约 1 紫水晶粉","page":"hexcasting:pattern/akashic/read"},{"name":"阿卡夏之策略","startDir":"EAST","angles":"eeeweeeeede","io":"vector, pattern, any →","summary":"输入阿卡夏记录坐标、键图案与目标 Iota，将其写入阿卡夏图书馆（受施法范围限制）。","cost":"约 1 紫水晶粉","page":"hexcasting:pattern/akashic/write"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../assets/images/hexcasting/spell_circle_akashic.png)

> 阿卡夏书架是阿卡夏图书馆的存储单元。
>
> 每一个阿卡夏书架可存储一个任意类型的iota，根据存储iota类型的不同，阿卡夏书架可以通过红石比较器输出强度为1~6的红石信号。
>
> 携带探知透镜可以查看阿卡夏书架所存储的iota，对阿卡夏书架使用空白卷轴可以将书架上的图案复制到卷轴上，潜行状态下右击阿卡夏书架可以清除阿卡夏书架上所存储的iota。

来源：[阿卡夏书架 - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599745.html)

### 配方

### 附注

[阿卡夏书架 - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599745.html)；MC百科编辑者；[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)。
