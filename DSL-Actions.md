# DSL — Actions

Las acciones se usan en `flow.nodes`.

```yaml
flow:
  nodes:
    - action: broadcast
      message: "&aHola"
```

Muchas acciones aceptan texto con placeholders `{var}` / `${var}` y expresiones MVEL con `= ...` (ver [Variables](DSL-Variables.md)).

## Lista de acciones por defecto

### `broadcast`

Broadcast a todo el servidor.

```yaml
- action: broadcast
  message: "&eUn evento inició: {event_id}"
```

### `send_participants` / `send_message`

Envía un mensaje a cada participante del runtime.

```yaml
- action: send_participants
  message: "&aEstás dentro del evento"
```

Alias: `send_message`.

### `set_variable`

Setea una variable (local o global según definición de variables del evento).

```yaml
- action: set_variable
  key: kills
  value: "= (kills == null ? 0 : kills) + 1"
```

Notas:

- Si `key` está vacío, no hace nada.
- El valor pasa por `ValueResolver` (expresiones MVEL, `${var}`, `{var}` en textos).

### `set_time`

Setea el tiempo del mundo.

```yaml
- action: set_time
  time: 6000
```

- `time` se resuelve con `ValueResolver`.
- Si no se puede parsear como duración, intenta usar el número directamente.

### `clear_weather`

Limpia tormenta y trueno.

```yaml
- action: clear_weather
```

### `spawn_lightning`

Invoca un rayo cerca del spawn del mundo.

```yaml
- action: spawn_lightning
```

### `execute_console_command`

Ejecuta un comando como consola.

```yaml
- action: execute_console_command
  command: "/say Hola desde consola"
```

- Remueve un `/` inicial si existe.

### `execute_player_command`

Ejecuta un comando como cada jugador participante.

```yaml
- action: execute_player_command
  command: "/msg {player} Hola"
```

Notas:

- Ejecuta `player.performCommand(...)`.
- Remueve un `/` inicial si existe.

### `log`

Logea al logger del servidor.

```yaml
- action: log
  message: "Estado actual: {state}"
```
