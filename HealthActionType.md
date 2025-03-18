inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_resource.html" target="_blank" rel="noopener noreferrer">Resource</a>

The type of action to perform. Used to apply [HealthModifier](HealthModifier)

## Description

These types are used to apply different [HealthModifer](HealthModifier) affects for different types of damage/healing.

> [!TIP]
> Developers can add health action types here to enable more modifiers.
> Adding more types is only useful if you want to enable separate [HealthModifier](HealthModifier) affects for each type.
>
> damage type examples: BLUDGEON, PIERCE, POISON, FIRE, LIGHTNING...
>
> heal type examples: POTION, MED_KIT, INJECTION, FOOD...

> [!IMPORTANT]
> It is recommended to move this and it's guid file out of the 'addon' folder when adding more custom types
> so this file isn't replaced when updating the plugin.

## Enumerations

### enum
```gdscript
enum Enum { NONE, MEDICINE, KINETIC }
```
* #### Enum NONE = 0
* #### Enum MEDICINE = 1
  The default type for `Health.Affect.HEAL` [Health.Affect](Health#affect).
* #### Enum KINETIC = 2
  The default type for `Health.Affect.Damage` [Health.Affect](Health#affect).