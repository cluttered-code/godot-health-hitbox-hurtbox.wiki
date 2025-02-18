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

|type|name      |default      |
|----|----------|-------------|
|int |current   |`DEFAULT_MAX`|
|int |max       |`DEFAULT_MAX`|
|bool|damageable|`true`       |
|bool|healable  |`true`       |
|bool|killable  |`true`       |
|bool|revivable |`true`       |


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

### damaged(entity: `Node`, amount: `int`, applied: `int`)

### died(entity: `Node`)

### healed(entity: `Node`, amount: `int`, applied: `int`)

### revived(entity: `Node`)

### first_hit(entity: `Node`)

### not_damageable(entity: `Node`)

### already_dead(entity: `Node`)

### not_killable(entity: `Node`)

### not_healable(entity: `Node`)

### full(entity: `Node`)

### already_full(entity: `Node`)

### not_revivable(entity: `Node`)


## Enumerations


### enum Action
* #### Action DAMAGE = 0
  * This action will apply damage and reduce `current` health.
* #### Action HEAL = 1
  * This action will apply healing and increase `current` health.


## Property Descriptions


## Method Descriptions
