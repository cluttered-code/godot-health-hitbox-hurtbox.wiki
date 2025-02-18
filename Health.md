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

|type|name      |default           |
|----|----------|------------------|
|int |current   |`DEFAULT_MAX: 100`|
|int |max       |`DEFAULT_MAX: 100`|
|bool|damageable|`true`            |
|bool|healable  |`true`            |
|bool|killable  |`true`            |
|bool|revivable |`true`            |

## Methods

|return type|function signature|
|-----------|------------------|
|void       |damage()          |
|void       |heal()            |
|float      |percent()         |
|void       |kill()            |
|void       |fill_health()     |
|bool       |is_dead()         |
|bool       |is_alive()        |
|bool       |is_full()         |

## Signals

#### damaged(entity: `Node`, amount: `int`, applied: `int`)



## Enumerations

### enum Action
* #### Action DAMAGE = 0
  * This action will apply damage and reduce `current` health.
* #### Action HEAL = 1
  * This action will apply healing and increase `current` health.

## Property Descriptions

## Method Descriptions
