## 空白促动石

### 功能与机制

空白促动石是制作各类功能促动石的基础载体，同时也可作为法术环中单纯改变媒质波传输平面的转接节点使用。

虽然本身不能启动法术环，但它会强制引导进入的媒质波沿自身箭头方向射出，用于搭建三维立体跨越平面的法术环；对其与特定职业的村民施放「剥离意识」即可转化为工具匠、制箭师或牧师促动石。

```hexpattern
{"title":"法术环专用图案组","ordered":false,"rotatable":true,"patterns":[{"name":"指路石之精思","startDir":"SOUTH_WEST","angles":"eaqwqae","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石所在方块的坐标向量。","page":"hexcasting:pattern/circle/impetus_pos"},{"name":"磁石之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewede","io":"→ vector","summary":"仅限法术环执行：返回当前法术环促动石朝向的单位向量。","page":"hexcasting:pattern/circle/impetus_dir"},{"name":"次要折角之精思","startDir":"SOUTH_WEST","angles":"eaqwqaewdd","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的西北靠下角点坐标。","page":"hexcasting:pattern/circle/bounds/min"},{"name":"主要折角之精思","startDir":"WEST","angles":"aqwqawaaqa","io":"→ vector","summary":"仅限法术环执行：返回法术环有效作用盒的东南靠上角点坐标。","page":"hexcasting:pattern/circle/bounds/max"}]}
```

![咒法学：法术环闭合回路与阿卡夏图书馆架构图](../../../../assets/images/hexcasting/spell_circle_akashic.png)

### 配方
