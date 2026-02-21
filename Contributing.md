# Contribuir

## Reportar bugs

Incluye:

- Versión del plugin
- Versión del servidor (Paper/Spigot) y Java
- Stacktrace (si aplica)
- Ejemplo mínimo de `events/*.yml` que reproduzca el problema
- `config.yml` relevante

## Proponer cambios

Recomendaciones:

- Mantener compatibilidad con Java 21 y Paper/Spigot 1.20+.
- Evitar cambios breaking en el DSL sin versionado.
- Si agregas una user-feature (nuevo comando/config/DSL), actualiza:
  - Wiki
  - `CHANGELOG.md`

## Estilo

- Código Java sin comentarios adicionales (a menos que el PR lo pida).
- Preferir nombres claros y consistentes con el proyecto.

## Build & tests

```bash
./gradlew test
./gradlew shadowJar
```
