## 工具匠促动石

### 功能与机制

工具匠促动石是手动触发型法术环启动核心，由空白促动石配合对应村民意识转化而成，玩家对其右键交互即可发射媒质波启动整座法术环。

法术环运行时直接从促动石内部消耗媒质（不会扣除玩家背包或生命值），需要通过漏斗或物流管道向其持续填入紫水晶类物品；使用探知透镜观察可实时查看剩余媒质储量，法术环默认作用范围限定在包住整个环路的最小长方体内。

```hexpattern
{"title":"法术环专用图案组","ordered":false,"rotatable":true,"patterns":[{"name":"指路石之精思","startDir":"SOUTH_WEST","angles":"eaqwqae","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石所在方块的坐标向量。","page":"hexcasting:pattern/circle/impetus_pos"},{"name":"磁石之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewede","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石朝向的单位向量。","page":"hexcasting:pattern/circle/impetus_dir"},{"name":"次要折角之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewdd","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的西北靠下角点坐标。","page":"hexcasting:pattern/circle/bounds/min"},{"name":"主要折角之精思","startDir":"WEST","angles":"aqwqawaaqa","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的东南靠上角点坐标。","page":"hexcasting:pattern/circle/bounds/max"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../../assets/images/hexcasting/spell_circle_akashic.png)

### 配方
