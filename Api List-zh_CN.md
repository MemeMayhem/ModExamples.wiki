
这里会列举`Api`中的函数列表，目前先放一些tutorial中没有提到的新增的api，后续会逐步完善。

```lua
---添加一个新的神器
---@param name string
---@param config table the relic config
---@param initializer fun(combat_unit:CombatUnit) add register callbacks when the relic is applied or loaded
---@param add_to_pool boolean whether add the relic to the relic pool, so it can appear in shop or drop from boss
Api:RegisterRelic(name, config, initializer, add_to_pool)

---在战斗中显示一些浮动文字，如伤害数字，特殊信息等
---@param combat_unit CombatUnit
---@param content string
---@param args FloatingCombatTextArgs
Api:DisplayFloatingCombatText(combat_unit, content, args)
---args 参数说明
---@class FloatingCombatTextArgs
---@field color string example "<color=red>" "<color=#54bdff>"
---@field size string example "<size=100%>"
---@field show_duration 文字出现的时间
---@field anim_duration 文字动画的时间
---@field anim_type number 动画类型: 0 - 跳入 1 - 升起
---@field center_at_unit boolean 文字会在combat_unit的中心显示
---@field horizontal_offset number 文字在combat_unit的水平偏移
---@field use_impact_offset boolean 文字会显示在击中特效上方
---@field offset_radius number 文字会以这个半径随机偏移


---在perk或者relic apply的时候触发一些自定义的事件
---使用示例请参考[模组样例]中的Advanced-Mod1
---@param name string
---@param callback fun(unit_data:CombatUnit, perk_or_relic_data:table, is_perk:boolean)
Api:RunPerkRelicOnApplyEvent(name, callback)

---返回一个[min, max]之间的随机整数，确保SL之后的结果相同
---@param min number
---@param max number
---@return number
Api:RandomInt(min, max)

---返回一个[min, max]之间的随机小数，确保SL之后的结果相同
---@param min number
---@param max number
---@return number
Api:RandomFloat(min, max)

---自定义某些事件只会在某些波次之间触发
---[min_wave, max_wave]是波次的范围，可以为nil，来表示没有上限或者下限
---@param choice_id string
---@param min_wave number|nil
---@param max_wave number|nil
Api:RegisterWaveRequiredChoices(choice_id, min_wave, max_wave)

---自定义某些波次只会出现这个事件
---[min_wave, max_wave]是波次的范围，不能为nil，如果两个相等则只会在这一波次出现，否则范围波次内都只会出现这个事件
---如果在该波次发现了多个满足条件的事件，则会从这些事件中随机选择一个
---@param choice_id string
---@param min_wave number
---@param max_wave number
---@param limit_characters table<string>|nil 角色id的列表，只有这些角色会触发这个事件，如果为空则所有角色都会触发（不建议这么做，因为会影响其他mod）
Api:RegisterWaveSpecialChoices(choice_id, min_wave, max_wave, limit_characters)

```