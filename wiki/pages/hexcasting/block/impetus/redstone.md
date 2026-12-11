## 牧师促动石

### 功能与机制

牧师促动石是红石触发且支持玩家远程绑定的最强法术环核心，接收到红石信号时立即发射媒质波执行环内所有石板图案。

手持存有玩家真名 Iota 的核心等物品右键牧师促动石，即可将该玩家与法术环绑定：此后无论被绑定玩家身处世界何方，其自身及周围小范围区域都始终视作处于法术环生效范围内。用探知透镜观察可查看当前绑定的玩家名称与内部剩余媒质。

```hexpattern
{"title":"法术环专用图案组","ordered":false,"rotatable":true,"patterns":[{"name":"指路石之精思","startDir":"SOUTH_WEST","angles":"eaqwqae","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石所在方块的坐标向量。","page":"hexcasting:pattern/circle/impetus_pos"},{"name":"磁石之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewede","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石朝向的单位向量。","page":"hexcasting:pattern/circle/impetus_dir"},{"name":"次要折角之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewdd","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的西北靠下角点坐标。","page":"hexcasting:pattern/circle/bounds/min"},{"name":"主要折角之精思","startDir":"WEST","angles":"aqwqawaaqa","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的东南靠上角点坐标。","page":"hexcasting:pattern/circle/bounds/max"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../../assets/images/hexcasting/spell_circle_akashic.png)

### 配方
