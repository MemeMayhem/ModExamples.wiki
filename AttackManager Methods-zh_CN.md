每一个 [CombatUnit](./CombatUnit%20Methods-zh_CN.md) 都有自己的 `AttackManager` 实例.
假设现在你有一个名为 `caster` 的 `CombatUnit` ，你可以通过如下方式访问它的 `AttackManager`:
```
local attack_manager = caster:Attack
```
以下是 `AttackManager` 的函数列表.

```
AttackManager:IsAttackCritical(caster)
    caster: CombatUnit
AttackManager:IsAttackDodged(target, missile_id)
    target: CombatUnit
    missile_id: string
    skip_animations: boolean
    is_temp: boolean
AttackManager:AddEmojiToDeck(emoji_id, count, index)
    emoji_id: string
    count: number
    index: number
AttackManager:RemoveEmojiFromDeck(emoji_id)
    emoji_id: string
AttackManager:GetEmojiDeck()
AttackManager:GetAvailableEmojiIdsInDeck()
AttackManager:HasRock()
AttackManager:NewMissileAttack(target, missile_id)
    target: CombatUnit
    missile_id: string
AttackManager:NewUltimateAttack(target, from_open_hand)
    target: CombatUnit
    from_open_hand: boolean
```