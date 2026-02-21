# Instalación

## 1) Compilar el plugin

CEE usa Gradle (Kotlin DSL) y genera un jar sombreado.

```bash
./gradlew shadowJar
```

El artefacto se genera en `build/libs/CustomEventEngine-<version>.jar`.

## 2) Instalar en el servidor

1. Copia el jar a `plugins/`.
2. Inicia el servidor.
3. Verifica que se haya creado `plugins/CustomEventEngine/` con:
   - `config.yml`
   - `messages.yml`
   - `events/`

## 3) Permisos

Los permisos están definidos en `plugin.yml`:

- `cee.admin` (default: op)
- `cee.view` (default: true)
- `cee.help` (default: true)

## 4) Recomendaciones

- Paper recomendado (por rendimiento y compatibilidad de API).
- Java 21.
- Para entornos grandes, revisa [Rendimiento](Performance.md) y el uso de `purge` en [Comandos](Commands.md).
