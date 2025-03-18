inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_resource.html" target="_blank" rel="noopener noreferrer">Resource</a>

An action that can be performed on a [Health](Health) component.


## Description

A `HealthAction` represents a single action that can performed on a [Health](Health) component to.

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