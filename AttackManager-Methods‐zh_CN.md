`AttackManager` 的函数列表.
每一个 [CombatUnit](./CombatUnit%20Methods-zh_CN.md) 都有自己的 `AttackManager` 实例. 你可以通过类似这种方式进行调用 `unit.Attack:NewMissileAttack(target, missile_id)`.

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