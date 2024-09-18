Method list of `CombatUnit`.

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