> [!warning]
> **This is a work in progress, more tutorials coming soon**

## Process and Data Flow
```mermaid
flowchart LR
  HitBox
  HitScan
  HurtBox
  Health

  HitBox -- detect collision and send **Actions** --> HurtBox
  HitScan -- detect collision and send **Actions** --> HurtBox
  HurtBox -- send **Actions** and **Modifiers** --> Health
```


## 2D
* [Basic Projectile](BasicProjectile) - The simplest [HitBox2D](HitBox2D) example