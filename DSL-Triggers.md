# DSL — Triggers

## `interval`

Default si no declaras `event.trigger`.

```yaml
event:
  trigger:
    type: interval
    every: 60s
```

- `every`: duración en ticks o con sufijos `ms/s/m/h/t`.

Notas:

- Si no existe un trigger registrado con el `type`, CEE cae a `interval` automáticamente.

## `command`

Dispara un evento al ejecutar un comando de jugador.

```yaml
event:
  trigger:
    type: command
    command: "/evento"
    permission: "cee.admin"
    cancel: true
```

- `command` (string):
  - Si está vacío, CEE escucha el patrón por defecto: `/cee event start <eventId> [world x z]`.
  - Si se define, el trigger se activa cuando el comando del jugador *empieza* con ese prefijo (por tokens).
- `permission` (string, default `cee.admin`): permiso requerido para que el trigger se active.
- `cancel` (bool, default `true`): cancela el comando original si el trigger se activó.

## Triggers “inside” (basados en eventos Bukkit)

Los siguientes triggers entregan `location` al motor (por lo tanto el target es el chunk de esa ubicación):

- `on_player_join`
- `on_player_death_inside`
- `on_player_damage_inside`
- `on_player_break_block_inside`
- `on_player_place_block_inside`
- `on_chunk_enter`
- `on_chunk_exit`
- `on_weather_change`
- `on_thunder_start`
- `on_world_difficulty_change` (polling)
- `on_entity_death_inside`
- `on_mob_spawn_inside`

Ejemplo:

```yaml
event:
  id: lightning_on_death
  trigger:
    type: on_player_death_inside
  flow:
    nodes:
      - action: spawn_lightning
```
