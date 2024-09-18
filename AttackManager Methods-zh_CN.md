每一个 [CombatUnit](./CombatUnit-Methods-zh_CN) 都有自己的 `AttackManager` 实例.
假设现在你有一个名为 `caster` 的 `CombatUnit` ，你可以通过如下方式访问它的 `AttackManager`:
```lua
local attack_manager = caster:Attack
```
以下是 `AttackManager` 的函数列表.

```lua
---@param caster CombatUnit
AttackManager:IsAttackCritical(caster)

---@param target CombatUnit
---@param missile_id string
AttackManager:IsAttackDodged(target, missile_id)

---@param emoji_id string
---@param count number
---@param count number
AttackManager:AddEmojiToDeck(emoji_id, count, index)

---@param emoji_id string
AttackManager:RemoveEmojiFromDeck(emoji_id)

AttackManager:GetEmojiDeck()

AttackManager:GetAvailableEmojiIdsInDeck()

AttackManager:HasRock()

---@param target CombatUnit
---@param missile_id string
AttackManager:NewMissileAttack(target, missile_id)

---@param target CombatUnit
---@param from_open_hand boolean
AttackManager:NewUltimateAttack(target, from_open_hand)
```