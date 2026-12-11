## 阿卡夏记录

### 功能与机制

阿卡夏记录是「阿卡夏图书馆」全局键值存储系统的控制入口，可将自定义图案映射为任意类型的 Iota 并由相连的阿卡夏书架统一保管。

使用「阿卡夏之策略」可将栈顶 Iota 以指定图案为键写入图书馆（需在施法距离内，消耗约 1 份紫水晶粉），而使用「阿卡夏之馏化」按图案读取时**完全不受距离限制**（同样消耗约 1 份紫水晶粉），相当于跨区块、跨距离随时调用的全局函数库与坐标数据库。书架与记录需通过直接贴合或阿卡夏桥接块联通（延伸不超过 128 格）；佩戴探知透镜可查看已存储的条目数量。

```hexpattern
{"title":"阿卡夏图书馆读写图案组","ordered":false,"rotatable":true,"patterns":[{"name":"阿卡夏之馏化","startDir":"WEST","angles":"qqqwqqqqqaq","io":"vector, pattern → any","summary":"输入阿卡夏记录坐标与键图案，跨距离无限制读取对应阿卡夏书架中保存的 Iota。","cost":"约 1 紫水晶粉","page":"hexcasting:pattern/akashic/read"},{"name":"阿卡夏之策略","startDir":"EAST","angles":"eeeweeeeede","io":"vector, pattern, any →","summary":"输入阿卡夏记录坐标、键图案与目标 Iota，将其写入阿卡夏图书馆（受施法范围限制）。","cost":"约 1 紫水晶粉","page":"hexcasting:pattern/akashic/write"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../assets/images/hexcasting/spell_circle_akashic.png)

> 阿卡夏记录是阿卡夏图书馆的控制核心，通过对 交易等级到达大师的图书管理员 与 阿卡夏桥接块 使用 剥离意识 法术可以将阿卡夏桥接块转换成阿卡夏记录。
>
> 【1.19+】阿卡夏记录不再直接参与控制阿卡夏书架存储iota，当阿卡夏记录与阿卡夏书架断开连接后，阿卡夏书架上存储的iota不会立刻消失。

来源：[阿卡夏记录 (Akashic Record) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599745.html)

### 配方

### 附注

[阿卡夏记录 (Akashic Record) - [HC]咒法学 (Hex Casting)](https://www.mcmod.cn/item/599745.html)；MC百科编辑者；[CC BY-NC-SA 3.0](https://creativecommons.org/licenses/by-nc-sa/3.0/)。
