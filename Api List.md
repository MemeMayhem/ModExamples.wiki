
There are some new APIs that are not mentioned in the tutorial, and they will be listed here. More APIs will be added later.

```lua
---Register a new relic
---@param name string
---@param config table the relic config
---@param initializer fun(combat_unit:CombatUnit) add register callbacks when the relic is applied or loaded
---@param add_to_pool boolean whether add the relic to the relic pool, so it can appear in shop or drop from boss
Api:RegisterRelic(name, config, initializer, add_to_pool)

---Display text in combat, like damage number, or status text 
---@param combat_unit CombatUnit
---@param content string
---@param args FloatingCombatTextArgs
Api:DisplayFloatingCombatText(combat_unit, content, args)
---args description
---@class FloatingCombatTextArgs
---@field color string example "<color=red>" "<color=#54bdff>"
---@field size string example "<size=100%>"
---@field show_duration number the duration of the floating text. There is a short, fixed fade in and our duration at the start and end, respectively. If duration this is longer than the anim_duration, this duration will be used.
---@field anim_duration number The duration of the animation. If this duration is longer than the show_duration, this duration will be used.
---@field anim_type number the animation of the floating text. 0 - Text pops in. 1 - text slowly floats upwards
---@field center_at_unit boolean the text will display at the unit center
---@field horizontal_offset number the text will display to the left or right of the unit
---@field use_impact_offset boolean the text will display above the impact FX
---@field offset_radius number the text will display at a random offset within this radius


---Trigger some custom events when a perk or relic is applied(when you get a new perk or relic)
---Check out Advanced-Mod1 of our [mod examples]
---@param name string
---@param callback fun(unit_data:CombatUnit, perk_or_relic_data:table, is_perk:boolean)
Api:RunPerkRelicOnApplyEvent(name, callback)

---Get a random integer between [min, max], ensure the same result after S/L
---@param min number
---@param max number
---@return number
Api:RandomInt(min, max)

---Get a random float between [min, max], ensure the same result after S/L
---@param min number
---@param max number
---@return number
Api:RandomFloat(min, max)

---Custom the choice to only appear in certain waves
---[min_wave, max_wave] are the range of waves, can be set to nil to indicate no lower or upper limit
---@param choice_id string
---@param min_wave number|nil
---@param max_wave number|nil
Api:RegisterWaveRequiredChoices(choice_id, min_wave, max_wave)

---Custom the choice to only appear in certain waves
---[min_wave, max_wave]are the range of waves (can't be nil). If they are equal, the event will only appear in this wave, otherwise it will appear in the range of waves．
---If more than one `RegisterWaveSpecialChoices` is registered in the same wave, the game will randomly select one of them.
---@param choice_id string
---@param min_wave number
---@param max_wave number
---@param limit_characters table<string>|nil list of character ids that can trigger this event, if empty then all characters can trigger this event (not recommended as it will affect other mods)
Api:RegisterWaveSpecialChoices(choice_id, min_wave, max_wave, limit_characters)

```