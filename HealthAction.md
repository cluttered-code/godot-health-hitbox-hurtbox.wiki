inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_resource.html" target="_blank" rel="noopener noreferrer">Resource</a>

An action that can be performed on a [Health](Health) component.


## Description

Tracks the health of an [entity](#entity) and emits various signals when changes to [current](#current) occur through [damage()](#damage) or [heal()](#heal) function calls.

Add this component as a direct child of an [entity](#entity) or by setting the exported variable. The [entity](#entity) will be sent with each signal to associate an [entity](#entity) with the health component that was affected.

The component can be used standalone or paired with a [HurtBox2D](HurtBox2D)/[HurtBox3D](HurtBox3D) to automatically invoke [damage()](#damage) and [heal()](#heal) when collisions are detected by [HitBox2D](HitBox2D)/[HitBox3D](HitBox3D) or [HitScan2D](HitScan2D)/[HitScan3D](HitScan3D) components.

## Tutorials

## Properties

|type                                         |name                     |default                |
|---------------------------------------------|-------------------------|-----------------------|
|[Health.Affect](Health#Affect)               |[affect](#affect)|`Health.Affect.DAMAGE`         |
|[HeathActionType.Enum](HealthActionType#Enum)|[type](#type)    |`HealthActionType.Enum.KINETIC`|
|int                                          |[amount](#amount)|`1`                            |

## Methods

|return|function                 |
|------|-------------------------|
|`HealthAction`|[new()](#new)    |
|`HeatlhAction`|[clone()](#clone)|

## Property Descriptions

### affect
```gdscript
@export var affect: Health.Affect = Health.Affect.DAMAGE
```
The affect this will have on a [Health](Health) component.

### type
```gdscript
@export var type: HealthActionType.Enum = HealthActionType.Enum.KINETIC
```
The type of action being performed, used to apply [HealthModifier](HealthModifier).

### amount
```gdscript
@export var amount: int = 1
```
The amount to apply to the [Health](Health) component.


## Method Descriptions

### new
```gdscript
new(affect: Health.Affect = Health.Affect.DAMAGE, type: HealthActionType.Enum = HealthActionType.Enum.KINETIC, amount: int = 1) -> HealthAction
```
Construct a new `HealthAction`.

### clone
```gdscript
clone() -> HealthAction
```
Duplicates and returns a new `HealthAction`. Can't use `duplicate()` because `_init()` has parameters.