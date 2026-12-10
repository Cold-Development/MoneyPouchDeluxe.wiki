# libreforge Integration

When **eco** and **libreforge** are installed, MoneyPouchDeluxe registers a libreforge effect, so you can use it in any libreforge plugin: Talismans, EcoItems, EcoArmor, EcoSkills, EcoPets, Reforges and the rest.

## `coldpouches_multiplier`

Multiplies what the player gets from opening pouches. The amount changes before the reveal, so the title already shows the boosted prize.

```yaml
effects:
  - id: coldpouches_multiplier
    args:
      multiplier: 1.05   # +5%  (1.10 = +10%, 2 = double)
      economies:         # optional, see below
        - vault
```

- `economies` limits the effect to pouches of those economy types. Use the `economytype` values from `pouches.yml`, like `vault`, `playerpoints` or `xp`; case doesn't matter, and `/mp economies` lists them. Leave the key out to boost every pouch.
- `multiplier` also accepts math expressions and placeholders, like every libreforge argument.
- When several of these effects are active at once, they multiply together: 1.05 × 1.10 = 1.155.
- You can use the usual libreforge `conditions` with it, for example only in one world or only with a permission.

## Example talismans

Two ready-made talismans:

| File | Bonus |
|---|---|
| `pouch_talisman_1.yml` | +5% |
| `pouch_talisman_2.yml` | +10% (higher level of I: holding both gives +10%, not +15.5%) |

Save them as `plugins/Talismans/talismans/pouch_talisman_1.yml` and `pouch_talisman_2.yml`, then run `/talismans reload`.

<details>
<summary><code>pouch_talisman_1.yml</code></summary>

```yaml
# Copy into plugins/Talismans/talismans/ and run /talismans reload
# +5% from every pouch opened (all pouches, all economies)

name: "&6Pouch Talisman I"
description:
  - "&8&oPouches give you &a+5% &8&omore rewards"

higher-level-of: []

item:
  item: player_head texture:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDZiYTYzMzQ0ZjQ5ZGQxYzRmNTQ4OGU5MjZiZjNkOWUyYjI5OTE2YTZjNTBkNjEwYmI0MGE1MjczZGM4YzgyIn19fQ==
  craftable: false
  recipe: []

effects:
  - id: coldpouches_multiplier
    args:
      multiplier: 1.05
      # Optional: only boost pouches of these economy types (the economytype from pouches.yml).
      # Leave it out to boost every pouch.
      # economies:
      #   - vault
      #   - playerpoints

conditions: []
```
</details>

<details>
<summary><code>pouch_talisman_2.yml</code></summary>

```yaml
# Copy into plugins/Talismans/talismans/ and run /talismans reload
# +10% from every pouch opened. Higher level of pouch_talisman_1: holding both only gives +10%.

name: "&6Pouch Talisman II"
description:
  - "&8&oPouches give you &a+10% &8&omore rewards"

higher-level-of:
  - pouch_talisman_1

item:
  item: player_head texture:eyJ0ZXh0dXJlcyI6eyJTS0lOIjp7InVybCI6Imh0dHA6Ly90ZXh0dXJlcy5taW5lY3JhZnQubmV0L3RleHR1cmUvNDZiYTYzMzQ0ZjQ5ZGQxYzRmNTQ4OGU5MjZiZjNkOWUyYjI5OTE2YTZjNTBkNjEwYmI0MGE1MjczZGM4YzgyIn19fQ==
  craftable: false
  recipe: []

effects:
  - id: coldpouches_multiplier
    args:
      multiplier: 1.10
      # Optional: only boost pouches of these economy types (the economytype from pouches.yml).
      # Leave it out to boost every pouch.
      # economies:
      #   - vault
      #   - playerpoints

conditions: []
```
</details>
 Give one with `/talismans give <player> pouch_talisman_1`.
