在我们的 [Mod Examples](https://github.com/MemeMayhem/ModExamples/) 中, 您经常会看到形式如下的代码:
```
combat_unit.Attack:RegisterOnMissileImpactCallback(name, function(level, attack_data, caster, target)
    if attack_data.missile_id == "my_power_rock" then
        for i = 1, level do
            combat_unit.Attack:NewMissileAttack(target, "attack_rock")
        end
    end
end)
```
在上面这个例子中, 回调函数参数中的 `caster` 和 `target` 都是 `CombatUnit` 类型的实例, 它们提供了很多很实用的方法.
此外，每个 `CombatUnit` 还包含一个 [AttackManager](./AttackManager%20Methods.md) 实例，它同样也提供了很多实用的方法.
假设现在你有一个名为 `caster` 的 `CombatUnit` ，你可以通过如下方式访问它的 `AttackManager`:
```
local attack_manager = caster:Attack
```

以下是`CombatUnit` 的函数列表.

```
CombatUnit:IsAlive()
CombatUnit:ApplyPerk(name, apply_event, skip_animations, is_temp)
    name: string
    apply_event: string
    skip_animations: boolean
    is_temp: boolean
CombatUnit:RemoveRelic(name)
    name: string
CombatUnit:ApplyRelic(name, apply_event, skip_animations)
    name: string
    apply_event: string
    skip_animations: boolean
CombatUnit:GetPerks()
CombatUnit:GetPerkLevel(name)
    name: string
CombatUnit:HasPerk(name)
    name: string
CombatUnit:GetRelics()
CombatUnit:GetRelicLevel(name)
    name: string
CombatUnit:HasRelic(name)
    name: string
CombatUnit:GetRawAttribute(key)
    key: string
CombatUnit:GetBoundedAttribute(key)
    key: string
CombatUnit:SetAttribute(key, value)
    key: string
    value: number
CombatUnit:ModifyAttribute(key, value, use_animation, skip_buffer)
    key: string
    value: number
    use_animation: boolean
    skip_buffer: boolean
CombatUnit:GetMaximumHealth()
CombatUnit:GetCurrentHealth()
CombatUnit:SetCurrentHealth(value)
    value: number
CombatUnit:ModifyCurrentHealth(value)
    value: number
CombatUnit:GetMaximumEnergy()
CombatUnit:GetCurrentEnergy()
CombatUnit:SetCurrentEnergy(value)
    value: number
CombatUnit:ModifyCurrentEnergy(value)
    value: number
CombatUnit:IsEnergyFull()
CombatUnit:HasBehavior(behavior_name)
    behavior_name: string
CombatUnit:GetAttackSpeed()
CombatUnit:GetHealthRegen()
CombatUnit:GetCritChance()
CombatUnit:GetDodgeChance()
CombatUnit:GetUltimateDamage()
CombatUnit:Heal(amount, digit_type)
    amount: number
    digit_type: table
CombatUnit:Damage(amount, caster, display_args)
    amount: number
    caster: CombatUnit
    display_args: table
CombatUnit:Shake(direction, is_big_shake)
    direction: number (0 or 1)
    is_big_shake: boolean
CombatUnit:Kill()
CombatUnit:UpdateEmojiMagazineUi()
CombatUnit:IsMob()
CombatUnit:IsHero()
CombatUnit:IsBoss()
CombatUnit:IsFinalBoss()
```