如果你是新手，请先阅读[新手教程](./Tutorial-zh_CN.md)。完成新手教程之后就可以开始制作自己的模组了。这里收集了一些大家经常问到的问题。如果你还有其他问题，可以在[github issues](../issues)里提问。

## 我的模组加载不进来或者加载错误

这一般是因为脚本文件有错误导致的。可以参考[Troubleshooting](./Troubleshooting)指南排查错误。如果还是没法解决，可以在[github issues](../issues)上传你的`Player.log`文件还有模组压缩包让我们帮忙看看。

## 怎么修改角色的初始属性和初始能力

教程里介绍了怎么设置初始子弹和神器，初始属性和能力也可以用同样的方式直接在角色数据里设置：

```lua
attributes = {
    start_gold = 1234,
},
perks = {
    "energy_on_ultimate",
    "heal_on_ultimate",
    "energy_on_start",
},
```

上面的代码会把角色的初始金币设成1234，然后还有3个初始能力。

更多的角色示例可以参考游戏里的角色数据：https://github.com/MemeMayhem/ModExamples/tree/main/References/CharacterData

## 能力和神器怎么修改角色属性？

能力和神器可以用`modifiy_attributes`来修改角色属性：

```lua
modify_attributes = {
    attack = 100,
},
```

加上以上代码的能力或者神器会在获得能力或神器时给角色增加100力量。

更多能力和神器的示例可以参考: [PerkData](https://github.com/MemeMayhem/ModExamples/blob/main/References/PerkData.lua.txt)和[RelicData](https://github.com/MemeMayhem/ModExamples/blob/main/References/RelicData.lua.txt).

## 在战斗中如何修改角色属性？

在战斗中可以临时修改角色属性或者永久修改，两者的写法不同。

```lua
combat_unit:RegisterOnCombatStartCallback(name, function (level, target)
    -- Modify the max health for the current battle.
    combat_unit:ModifyAttribute("health_maximum", 1000, false)
end)
combat_unit:RegisterOnCombatEndCallback(name, function (level, target)
    -- Modify the max health that persists.
    combat_unit.run_instance:ModifySavedPerkDataAttributes("health_maximum", 100)
end)
```

上面第一段代码会在代码开始时给角色增加1000生命上限，临时增加的上限会在战斗结束时移除。第二段代码会在战斗结束时永久增加生命上限100。

## 怎样实现一个像flex_quest/努力锻炼这样的能力？

实现像flex_quest/努力锻炼这样有计数器的能力需要添加一个自定义属性，然后在事件回调函数里使用和修改它。这里有一个完整的示例：https://github.com/MemeMayhem/ModExamples/tree/main/Medium-PerkQuest。
