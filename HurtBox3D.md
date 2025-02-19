![inspector](https://raw.githubusercontent.com/cluttered-code/godot-health-hitbox-hurtbox/refs/heads/main/images/hurtbox_inspector.png)

inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_area3d.html" target="_blank" rel="noopener noreferrer">Area3D</a>

Enables collision detection and acts as a passthrough for a [Health](Health) component.


## Description


## Tutorials


## Properties

|type            |name                                   |default|
|----------------|---------------------------------------|-------|
|[Health](Health)|[health](#health)                      |`null` |
|float           |[damage_multiplier](#damage_multiplier)|`1.0`  |
|float           |[heal_multiplier](#heal_multiplier)    |`1.0`  |


## Methods

|return|function           |
|------|-------------------|
|void  |[damage()](#damage)|
|void  |[heal()](#heal)    |


## Property Descriptions

### health
```gdscript
@export var health: Health = null
```
&nbsp;&nbsp;&nbsp;&nbsp;`REQUIRED` The [Health](Health) component this component is detecting collisions for and relaying function calls to.

### damage_multiplier
```gdscript
@export var damage_multiplier: float = 1.0
```
&nbsp;&nbsp;&nbsp;&nbsp;The multiplier to dampen or exaggerate damage amount passed through this component. A HurtBox representing a head shot might have a value greater than 1; like `2.0`. A piece of armor might have a value less than 1; such as `0.8`. To reverse the affects of damage and apply healing set a negative value `-1.0`.

### heal_multiplier
```gdscript
@export var heal_multiplier: float = 1.0
```
&nbsp;&nbsp;&nbsp;&nbsp;The multiplier to dampen or exaggerate heal amount passed through this component.


## Method Descriptions

### damage
```gdscript
damage(amount: int) -> void
```
&nbsp;&nbsp;&nbsp;&nbsp;Multipies the specified amount by [damage_multiplier](#damage_multiplier) and passed to [Health.damage()](Health#damage) or [Health.heal()](Health#heal) as needed.

### heal
```gdscript
heal(amount: int) -> void
```
&nbsp;&nbsp;&nbsp;&nbsp;Multipies the specified amount by [heal_multiplier](#heal_multiplier) and passed to [Health.heal()](Health#heal) or [Health.damage()](Health#damage) as needed.