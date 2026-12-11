## 制箭师促动石

### 功能与机制

制箭师促动石是视线触发型法术环启动核心，当玩家将准星持续注视该方块片刻后便会自动激发媒质波运行整座法术环。

同样需要通过漏斗等方式向其供给紫水晶媒质，非常适合制作免按钮的视线感应机关、自动门禁或无接触远程开关。

```hexpattern
{"title":"法术环专用图案组","ordered":false,"rotatable":true,"patterns":[{"name":"指路石之精思","startDir":"SOUTH_WEST","angles":"eaqwqae","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石所在方块的坐标向量。","page":"hexcasting:pattern/circle/impetus_pos"},{"name":"磁石之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewede","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石朝向的单位向量。","page":"hexcasting:pattern/circle/impetus_dir"},{"name":"次要折角之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewdd","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的西北靠下角点坐标。","page":"hexcasting:pattern/circle/bounds/min"},{"name":"主要折角之精思","startDir":"WEST","angles":"aqwqawaaqa","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的东南靠上角点坐标。","page":"hexcasting:pattern/circle/bounds/max"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../../assets/images/hexcasting/spell_circle_akashic.png)

### 配方
