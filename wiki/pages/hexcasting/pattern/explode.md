## 爆炸

移除栈顶的数和向量，并在所给位置产生一次强度为所给数的爆炸。

强度为 3 的爆炸与苦力怕的爆炸相当，4 则与 TNT 的相当。自然倒是不让我产生强度大于 10 的爆炸。

奇怪的是，这种爆炸伤不到我。也许是因为这爆炸是我引起的？

强度为 0 时消耗极少量媒质，每加一级强度多消耗 3 个紫水晶粉。

```hexpattern
{"title":"爆炸","rotatable":true,"patterns":[{"name":"爆炸","startDir":"EAST","angles":"aawaawaa","io":"vector, number →","summary":"在给定位置引发指定强度（0~10）的爆炸，且该爆炸不会伤害施法者自身。","cost":"1 + 3×强度 紫水晶粉"}]}
```

### 属性

- 所属分组：基础法术
- 栈变化：`vector, number →`
- 媒质消耗：1 + 3×强度 紫水晶粉
- 标准转角序列：`aawaawaa`

返回 [常用咒法图案](wiki:hexcasting:category/common_pattern) 或 [咒法图案](wiki:hexcasting:category/pattern)。
