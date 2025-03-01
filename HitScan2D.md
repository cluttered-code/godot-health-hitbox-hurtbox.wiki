![inspector](https://raw.githubusercontent.com/cluttered-code/godot-health-hitbox-hurtbox/refs/heads/main/images/hit_scan_2d_inspector.png)

inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_raycast2d.html" target="_blank" rel="noopener noreferrer">RayCast2D</a>

Detects [HurtBox2D](HurtBox2D) components to automatically apply damage or healing.


## Description

Detects [HurtBox2D](HurtBox2D) components to automatically apply damage or healing. Can also detect collisions with [HitBox2D](HitBox2D) components.

[hurt_box_entered](#hurt_box_entered), [hit_box_entered](#hit_box_entered), and [action_applied](action_applied) signals are provided to enable complex interactions.

>[!warning]
> **The `Collison Mask` needs to be set so [HurtBox2D](HurtBox2D) and [HitBox2D](HitBox2D) collisions can be detect.**

>[!warning]
> **Collisions with [HitBox2D](HitBox2D) are asymmetric, they can only be detected from `HitScan2D`. Interactions will have to be
> initiated from this component.**


## Tutorials


## Properties

|type                               |name                                   |default |
|-----------------------------------|---------------------------------------|--------|
|[Health.Action](Health#enum-action)|[action](#action)                      |`DAMAGE`|
|int                                |[amount](#amount)                      |`1`     |


## Signals

### hit_box_entered
```gdscript
signal hit_box_entered(hit_box: HitBox2D)
```
Emitted when colliding with a [HitBox2D](HitBox2D). Useful for interactions between projectiles.

* **hit_box** is the other [HitBox2D](HitBox2D) being collided with.

### hurt_box_entered
```gdscript
signal hurt_box_entered(hurt_box: HurtBox2D)
```
Emitted when colliding with a [HurtBox2D](HurtBox2D). Will apply `DAMAGE` or `HEAL` to [HurtBox2D](HurtBox2D) after emitting.

* **hurt_box** is the [HurtBox2D](HurtBox2D) being collided with.

### action_applied
```gdscript
signal action_applied(hurt_box: HurtBox2D)
```
Emitted after `DAMAGE` or `HEAL` is applied to [HurtBox2D](HurtBox2D).

* **hurt_box** is the [HurtBox2D](HurtBox2D) the action was applied to.

### unknown_area_entered
```gdscript
signal unknown_area_entered(area: Area2D)
```
Emitted when colliding with an `Area2D` that isn't a [HurtBox2D](HurtBox2D) or another [HitBox2D](HitBox2D).

* **area** is the `Area2D` being collided with.


## Property Descriptions

### action
```gdscript
@export var action: Health.Action = Health.Action.DAMAGE
```
The [Health.Action](Health#enum-action) to perfrom on the affected [Health](Health) component.

### amount
```gdscript
@export var amount: int = 1
```
The amount of the [Health.Action](Health#enum-action) to perfrom on the affected [Health](Health) component.


## Method Descriptions

### fire
```gdscript
func fire() -> void
```
Performs `get_collider()` to determine if any [HurtBox2D](HurtBox2D) or [HitBox2D](HitBox2D) components are being collied with. Appropriate signals will be sent and `DAMAGE` or `HEAL` applied to [HurtBox2D](HurtBox2D).

