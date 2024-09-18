In our [Mod Examples](https://github.com/MemeMayhem/ModExamples/), you often see something like this:
```
combat_unit.Attack:RegisterOnMissileImpactCallback(name, function(level, attack_data, caster, target)
    if attack_data.missile_id == "my_power_rock" then
        for i = 1, level do
            combat_unit.Attack:NewMissileAttack(target, "attack_rock")
        end
    end
end)
```
In above example, both `caster` and `target` in the callback function parameters are `CombatUnit` type instance, which provides bunch of useful methods.
Besides, each `CombatUnit` also has a [AttackManager](./AttackManager%20Methods.md) instance, which also provides useful methods.
Assuming you have a `CombatUnit` called `caster`, you can access its `AttackManager` like this:
```
local attack_manager = caster:Attack
```

Below is the method list of `CombatUnit`.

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