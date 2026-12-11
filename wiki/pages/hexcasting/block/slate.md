## 石板

### 功能与机制

石板是搭建「法术环」自动施法结构的核心载体，可附着于方块的任意六个表面，用于刻录并串联依次执行的咒术图案。

副手持有空白石板施放「书吏之策略」可将图案镌刻其上，放置在世界中后不仅可做墙面符文装饰，更能在被促动石发射的媒质波穿过时自动执行所刻图案。只要将促动石、石板与导向石按单向无歧义路径首尾闭合，就能建成全自动运行的法术环。

```hexpattern
{"title":"法术环专用图案组","ordered":false,"rotatable":true,"patterns":[{"name":"指路石之精思","startDir":"SOUTH_WEST","angles":"eaqwqae","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石所在方块的坐标向量。","page":"hexcasting:pattern/circle/impetus_pos"},{"name":"磁石之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewede","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石朝向的单位向量。","page":"hexcasting:pattern/circle/impetus_dir"},{"name":"次要折角之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewdd","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的西北靠下角点坐标。","page":"hexcasting:pattern/circle/bounds/min"},{"name":"主要折角之精思","startDir":"WEST","angles":"aqwqawaaqa","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的东南靠上角点坐标。","page":"hexcasting:pattern/circle/bounds/max"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../assets/images/hexcasting/spell_circle_akashic.png)

### 配方
