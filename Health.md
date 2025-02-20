![inspector](https://raw.githubusercontent.com/cluttered-code/godot-health-hitbox-hurtbox/refs/heads/main/images/health_inspector.png)

inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_node.html" target="_blank" rel="noopener noreferrer">Node</a>

Tracks the health of an entity.


## Description

Tracks the health of an [entity](#entity) and emits various signals when changes to [current](#current) occur through [damage()](#damage) or [heal()](#heal) function calls.

Add this component as a direct child of an [entity](#entity) or by setting the exported variable. The [entity](#entity) will be sent with each signal to associate an [entity](#entity) with the health component that was affected.

The component can be used standalone or paired with a [HurtBox2D](HurtBox2D)/[HurtBox3D](HurtBox3D) to automatically invoke [damage()](#damage) and [heal()](#heal) when collisions are detected by [HitBox2D](HitBox2D)/[HitBox3D](HitBox3D) or [HitScan2D](HitScan2D)/[HitScan3D](HitScan3D) components.


## Tutorials


## Constants
|type|name       |value|
|----|-----------|-----|
|int |DEFAULT_MAX|100  |


## Properties

|type|name                     |default       |
|----|-------------------------|--------------|
|int |[current](#current)      |`DEFAULT_MAX` |
|int |[max](#max)              |`DEFAULT_MAX` |
|Node|[entity](#entity)        |`get_parent()`|
|bool|[damageable](#damageable)|`true`        |
|bool|[healable](#healable)    |`true`        |
|bool|[killable](#killable)    |`true`        |
|bool|[revivable](#revivable)  |`true`        |


## Methods

|return|function                     |
|------|-----------------------------|
|void  |[damage()](#damage)          |
|void  |[heal()](#heal)              |
|float |[percent()](#percent)        |
|void  |[kill()](#kill)              |
|void  |[fill_health()](#fill_health)|
|bool  |[is_dead()](#is_dead)        |
|bool  |[is_alive()](#is_alive)      |
|bool  |[is_full()](#is_full)        |


## Signals

### damaged
```gdscript
damaged(entity: Node, amount: int, applied: int, multiplier: float)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after damage is applied to [current](#current) health.

* **entity** is the Node in the [entity](#entity) property.
* **amount** is the amount specified when `damage()` is called.
* **applied** is the amount [current](#current) was actually reduced by. Only different when `amount` would have made [current](#current) negative.
* **multiplier** is the value amount is multiplied by to determine how much to apply.

### died
```gdscript
died(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after damage is applied to [current](#current) health and death has occured.

* **entity** is the Node in the [entity](#entity) property.

### healed
```gdscript
healed(entity: Node, amount: int, applied: int, multiplier: float)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after healing is applied to [current](#current) health.

* **entity** is the Node in the [entity](#entity) property.
* **amount** is the amount specified when `heal()` is called.
* **applied** is the amount [current](#current) was actually increased by. Only different when `amount` would have made [current](#current) greater than [max](#max).
* **multiplier** is the value amount is multiplied by to determine how much to apply.

### revived
```gdscript
revived(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after healing is applied to [current](#current) health when entity was previously dead.

* **entity** is the Node in the [entity](#entity) property.

### already dead
```gdscript
already_dead(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to damage an entity that is already dead.

* **entity** is the Node in the [entity](#entity) property.

### already full
```gdscript
already_full(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to heal an entity that is already full.

* **entity** is the Node in the [entity](#entity) property.

### first hit
```gdscript
first_hit(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when damage was applied to an entity that had full health.

* **entity** is the Node in the [entity](#entity) property.

### full
```gdscript
full(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when healing was applied to an entity that now has full health.

* **entity** is the Node in the [entity](#entity) property.

### not damageable
```gdscript
not_damageable(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to damage to an entity and [damageable](#damageable) is set to `false`.

* **entity** is the Node in the [entity](#entity) property.

### not healable
```gdscript
not_healable(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to heal an entity and [healable](#healable) is set to `false`. 

* **entity** is the Node in the [entity](#entity) property.

### not killable
```gdscript
not_killable(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to damage an entity that would kill them and [killable](#killable) is set to `false`.

* **entity** is the Node in the [entity](#entity) property.

### not revivable
```gdscript
not_revivable(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to heal and entity that is dead and [revivable](#revivable) is set to `false`.

* **entity** is the Node in the [entity](#entity) property.


## Enumerations


### enum Action
* #### Action DAMAGE = 0
  This action will apply damage and reduce [current](#current) health.
* #### Action HEAL = 1
  This action will apply healing and increase [current](#current) health.


## Property Descriptions

### current
```gdscript
@export var current: int = DEFAULT_MAX
```
&nbsp;&nbsp;&nbsp;&nbsp;The current amount of health. Value is clamped in setter between [0, [max](#max)]

### max
```gdscript
@export var max: int = MAX_DEFAULT
```
&nbsp;&nbsp;&nbsp;&nbsp;The maximum amount of health. Value cannot be less than 1, setter will update [current](#current) to remain in the bound of a new max.

### entity
```gdscript
@export var entity: Node = get_parent()
```
&nbsp;&nbsp;&nbsp;&nbsp;The `Node` this component is associated with. All signals will pass this entity so listeners will know which entity's health was affected. If this health component isn't a direct child of the entity it is associated with this variable can be set to any desired Node.

### damageable
```gdscript
@export var damageable: bool = true
```
&nbsp;&nbsp;&nbsp;&nbsp;Damage can be applied when this is `true`.

### healable
```gdscript
@export var healable: bool = true
```
&nbsp;&nbsp;&nbsp;&nbsp;Healing can be applied when this is `true`.

### killable
```gdscript
@export var killable: bool = true
```
&nbsp;&nbsp;&nbsp;&nbsp;[entity](#entity) can be killed when this is `true`.

### revivable
```gdscript
@export var revivable: bool = true
```
&nbsp;&nbsp;&nbsp;&nbsp;[entity](#entity) can be revived when this is `true`.


## Method Descriptions

### damage
```gdscript
damage(amount: int, multiplier: float = 1.0) -> void
```
&nbsp;&nbsp;&nbsp;&nbsp;Decrement [current](#current) if applicable and emit signals that apply.

### heal
```gdscript
heal(amount: int, multiplier: float = 1.0) -> void
```
&nbsp;&nbsp;&nbsp;&nbsp;Increment [current](#current) if applicable and emit signals that apply.

### percent
```gdscript
percent() -> float
```
&nbsp;&nbsp;&nbsp;&nbsp;Returns the calculated percent [current](#current) divided by [max](#max). Perfect for updating progress bars.

### kill
```gdscript
kill() -> void
```
&nbsp;&nbsp;&nbsp;&nbsp;Decrement [current](#current) to 0 if and emit signals that apply.

### fill_health
```gdscript
fill_health() -> void
```
&nbsp;&nbsp;&nbsp;&nbsp;Increment [current](#current) to [max](#max) and emit signals that apply.

### is_dead
```gdscript
is_dead() -> bool
```
&nbsp;&nbsp;&nbsp;&nbsp;Returns `true` when [current](#current) is 0 and [killable](#killable) is `true`.

### is_alive
```gdscript
is_alive() -> bool
```
&nbsp;&nbsp;&nbsp;&nbsp;Returns `true` when [is_dead()](#is_dead) is `false`.

### is_full
```gdscript
is_full() -> bool
```
&nbsp;&nbsp;&nbsp;&nbsp;Returns `true` when [current](#current) equals [max](#max).