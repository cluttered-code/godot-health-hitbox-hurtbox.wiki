inherits: <a href="https://docs.godotengine.org/en/latest/classes/class_resource.html" target="_blank" rel="noopener noreferrer">Resource</a>

A `HealthModidifier` applies more information to a [HealthAction](HealthAction).


## Description

A `HealthModifier` applies additional information to a [HealthAction](HealthAction) adjusting amount and changing affects and types.

## Tutorials

## Properties

|type                                         |name                             |default                     |
|---------------------------------------------|---------------------------------|----------------------------|
|int                                          |incrementer                      |`0`                         |
|float                                        |multiplier                       |`1.0`                       |
|[Health.Affect](Health#Affect)               |[convert_affect](#convert_affect)|`Health.Affect.NONE`        |
|[HeathActionType.Enum](HealthActionType#enum)|[convert_type](#convert_type)    |`HealthActionType.Enum.NONE`|

## Methods

|return|function                 |
|------|-------------------------|
|`HealthModifier`|[new()](#new)    |
|`HeatlhModifier`|[clone()](#clone)|

## Property Descriptions

### incrementer
```gdscript
@export var incrementer: int = 0
```
The value to add to the [HealthAction](HealthAction) amount, positive or negative. Added before [multiplier](#multiplier) calculated.

### multiplier
```gdscript
@export var multiplier: float = 1.0
```
The value

### convert_affect
```gdscript
@export var convert_affect: Health.Affect = Health.Affect.NONE
```
Changes the affect this will have on a [Health](Health) component.

### convert_type
```gdscript
@export var convert_type: HealthActionType.Enum = HealthActionType.Enum.NONE
```
Change the type of action being performed, used to apply [HealthModifier](HealthModifier).


## Method Descriptions

### new
```gdscript
new(
	incrementer: int = 0,
	multiplier: float = 1.0,
	convert_affect: Health.Affect = Health.Affect.NONE,
	convert_type: HealthActionType.Enum = HealthActionType.Enum.NONE
) -> HealthModifier
```
Construct a new `HealthModifier`.

### clone
```gdscript
clone() -> HealthModifier
```
Duplicates and returns a new `HealthModifier`. Can't use `duplicate()` because `_init()` has parameters.