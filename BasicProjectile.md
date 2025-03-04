## Description

The basic projectile uses constant values and destorys itself after a collision with a [HurtBox2D](HurtBox).

## Scene

[basic_projectile.tscn](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/blob/main/tutorials/2d/basic_projectile/basic_projectile.tscn)

![Basic Projectile Scene](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/blob/main/tutorials/2d/basic_projectile/images/scene.png)

> [!IMPORTANT]
> all sprites from projectiles to characters should point in the same direction for transforms to work properly, I always default to the `right`.

* [Node2D](https://docs.godotengine.org/en/stable/classes/class_node2d.html)
  * [Sprite2D](https://docs.godotengine.org/en/stable/classes/class_sprite2d.html)
  * [HitBox2D](HitBox2D)
    * [CollisionShape2D](https://docs.godotengine.org/en/stable/classes/class_collisionshape2d.html)

## Script
[basic_projectile.gd](https://github.com/cluttered-code/godot-health-hitbox-hurtbox/blob/main/tutorials/2d/basic_projectile/basic_projectile.gd)

> [!CAUTION]
> **`hit_box.ignore_collisions = true` should be set when calling `queue_free()` to avoid collisions with other components.**

```gdscript
class_name BasicProjectile extends Node2D

const SPEED: float = 600.0

@onready var hit_box: HitBox2D = $HitBox2D


func _ready() -> void:
	hit_box.action_applied.connect(_on_action_applied)


func _physics_process(delta: float) -> void:
	position += transform.x * SPEED * delta


func _on_action_applied(_hurt_box: HurtBox2D) -> void:
	hit_box.ignore_collisions = true
	queue_free()
```

## Instantiate

Outside of the projectile use a `Mark2D` to spawn the projectile and set transform to `global_transform`.

```gdscript
func shoot():
	var projectile := basic_projectile_scene.instantiate()
	owner.add_child(projectile)
	projectile.transform = $Marker2D.global_transform
```