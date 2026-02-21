# Quickstart

## Crear un evento mínimo

Crea `plugins/CustomEventEngine/events/hello.yml`:

```yaml
event:
  id: hello

  trigger:
    type: interval
    every: 60s

  flow:
    nodes:
      - action: broadcast
        message: "&a[CEE] Hola desde {event_id} en {world}!"
```

Notas:

- Si no declaras `event.id`, por defecto CEE usa el nombre del archivo sin `.yml`.
- El trigger por defecto es `interval` con `every: 60s`.

## Ejecutarlo manualmente

Puedes iniciarlo en un chunk concreto:

```text
/cee event start hello <mundo> <x> <z>
```

- `<x> <z>` pueden interpretarse como coordenadas de bloque o de chunk según el comando (CEE intenta resolver ambas en algunos subcomandos).

## Ver estado y detener

```text
/cee event status <mundo> <x> <z>
/cee event stop <mundo> <x> <z>
```

## Siguiente paso

- Aprende el esquema completo: [Referencia DSL](DSL-Reference.md)
- Añade variables, condiciones y scopes: [Variables](DSL-Variables.md) · [Conditions](DSL-Conditions.md) · [Scope/Target](DSL-Reference.md#scope-y-target)
