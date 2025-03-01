![inspector](https://raw.githubusercontent.com/cluttered-code/godot-health-hitbox-hurtbox/refs/heads/main/images/hit_box_3d_inspector.png)

inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_area3d.html" target="_blank" rel="noopener noreferrer">Area3D</a>

Detects [HurtBox3D](HurtBox3D) components to automatically apply damage or healing.


## Description

Detects [HurtBox3D](HurtBox3D) components to automatically apply damage or healing. Can also detect collisions with other `HitBox3D` components.

[hurt_box_entered](#hurt_box_entered) and [hit_box_entered](#hit_box_entered) signals are provided to enable the User to create more complex interactions.

> [!CAUTION]
> **`hit_box.ignore_collisions = true` should be set when calling `queue_free()` to avoid collisions with other components.**

>[!warning]
> **The `Collison Mask` needs to be set so [HurtBox3D](HurtBox3D) and [HitBox3D](HitBox3D) collisions can be detect.
> `Collision Layer` is optional. It needs to be set to enable collision detection by [HitScan3D](HitScan3D) and other [HitBox3D](HitBox3D) components.**


## Tutorials


## Properties

|type                               |name                                   |default |
|-----------------------------------|---------------------------------------|--------|
|[Health.Action](Health#enum-action)|[action](#action)                      |`DAMAGE`|
|int                                |[amount](#amount)                      |`1`     |
|bool                               |[ignore_collisions](#ignore_collisions)|`false` |


## Signals

### hit_box_entered
```gdscript
signal hit_box_entered(hit_box: HitBox2D)
```
Emitted when colliding with another `HitBox2d`. Useful for interactions between projectiles and melee weapons.

* **hit_box** is the other `HitBox3D` being collided with.

### hurt_box_entered
```gdscript
signal hurt_box_entered(hurt_box: HurtBox3D)
```
Emitted when colliding with a [HurtBox3D](HurtBox3D). Will apply `DAMAGE` or `HEAL` to [HurtBox3D](HurtBox3D) after emitting.

* **hurt_box** is the [HurtBox3D](HurtBox3D) being collided with.

### action_applied
```gdscript
signal action_applied(hurt_box: HurtBox3D)
```
Emitted after `DAMAGE` or `HEAL` is applied to [HurtBox3D](HurtBox3D).

* **hurt_box** is the [HurtBox2D](HurtBox2D) the action was applied to.

### unknown_area_entered
```gdscript
signal unknown_area_entered(area: Area2D)
```
Emitted when colliding with an `Area2D` that isn't a [HurtBox3D](HurtBox3D) or another `HitBox3D`.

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

### ignore_collisions
```gdscript
@export var ignore_collisions: bool = false
```
The [Health.Action](Health#enum-action) to perfrom on the affected [Health](Health) component.
