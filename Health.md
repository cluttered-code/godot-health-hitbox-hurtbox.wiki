inherits: [Node](https://docs.godotengine.org/en/latest/classes/class_node.html)

Tracks the health of an entity.


## Description

Tracks the health of an entity.


## Tutorials


## Constants
|type|name       |value|
|----|-----------|-----|
|int |DEFAULT_MAX|100  |


## Properties

|type|name      |default       |
|----|----------|--------------|
|int |[current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default)|`DEFAULT_MAX`|
|int |[max](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-max--max_default)|`DEFAULT_MAX` |
|Node|[entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent)|`get_parent()`|
|bool|damageable|`true`        |
|bool|healable  |`true`        |
|bool|killable  |`true`        |
|bool|revivable |`true`        |


## Methods

|return|signature    |
|------|-------------|
|void  |damage()     |
|void  |heal()       |
|float |percent()    |
|void  |kill()       |
|void  |fill_health()|
|bool  |is_dead()    |
|bool  |is_alive()   |
|bool  |is_full()    |


## Signals

### damaged
```gdscript
damaged(entity: Node, amount: int, applied: int)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after damage is applied to [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) health.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.
* **amount** is the amount specified when `damage()` is called.
* **applied** is the amount [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) was actually reduced by. Only different when `amount` would have made [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) negative.

### died
```gdscript
died(entity: Node)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after damage is applied to [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) health and death has occured.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### healed
```gdscript
healed(entity: `Node`, amount: `int`, applied: `int`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after healing is applied to [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) health.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.
* **amount** is the amount specified when `heal()` is called.
* **applied** is the amount [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) was actually increased by. Only different when `amount` would have made [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) greater than [max](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-max--max_default).

### revived
```gdscript
revived(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted after healing is applied to [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) health when entity was previously dead.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### already dead
```gdscript
already_dead(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to damage an entity that is already dead.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### already full
```gdscript
already_full(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to heal an entity that is already full.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### first hit
```gdscript
first_hit(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when damage was applied to an entity that had full health.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### full
```gdscript
full(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when healing was applied to an entity that now has full health.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### not damageable
```gdscript
not_damageable(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to damage to an entity and `damageable` is set to `false`.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### not healable
```gdscript
not_healable(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to heal an entity and `healable` is set to `false`. 

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### not killable
```gdscript
not_killable(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to damage an entity that would kill them and `killable` is set to `false`.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.

### not revivable
```gdscript
not_revivable(entity: `Node`)
```
&nbsp;&nbsp;&nbsp;&nbsp;Emitted when attempting to heal and entity that is dead and `revivable` is set to `false`.

* **entity** is the Node in the [entity](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#node-entity--get_parent) property.


## Enumerations


### enum Action
* #### Action DAMAGE = 0
  This action will apply damage and reduce [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) health.
* #### Action HEAL = 1
  This action will apply healing and increase [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) health.


## Property Descriptions

### current
```gdscript
@export var current: int = DEFAULT_MAX
```
&nbsp;&nbsp;&nbsp;&nbsp;The current amount of health. Value is clamped in setter between [0, [max](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-max--max_default)]

### max
```gdscript
@export var max: int = MAX_DEFAULT
```
&nbsp;&nbsp;&nbsp;&nbsp;The maximum amount of health. Value cannot be less than 1, setter will update [current](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/wiki/Health#int-current--max_default) to remain in the bound of a new max.

### `Node` entity = `get_parent()`
&nbsp;&nbsp;&nbsp;&nbsp;The `Node` this component is associated with. All signals will pass this entity so listeners will know which entity's health was affected.current: int = MAX_DEFAULT


## Method Descriptions
