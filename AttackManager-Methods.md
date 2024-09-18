Method list of `AttackManager`.
Each [CombatUnit](./CombatUnit%20Methods.md) has its own `AttackManager` instance. You can access the instance like this `unit.Attack:NewMissileAttack(target, missile_id)`.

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