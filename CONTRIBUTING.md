# Cómo contribuir

Este archivo es la guía por omisión de los repositorios de la organización que no tengan su propio `CONTRIBUTING.md`. Cada repositorio con servidor o despliegue puede ampliarla.

## Flujo de ramas

```
rama de trabajo (feature/*, fix/*) ──PR──> dev ──PR──> main ──etiqueta vX.Y.Z──> producción
```

- **Nunca** se hace push ni PR directo a `main`. Todo entra por PR a `dev`; de `dev` a `main` se promueve con otro PR.
- `dev` se despliega al entorno de Desarrollo, `main` a Preproducción y una etiqueta de versión a Producción, esta última con aprobación manual. Cada entorno usa su propia base de datos.
- Cambios hechos con cualquier herramienta (a mano o con asistentes de IA) siguen el mismo camino: PR a `dev`.
- Nunca se publican claves, tokens ni secretos en commits, issues ni PR.

## Repositorios sin código

Los que solo guardan documentos o plantillas (como este) no tienen entornos ni despliegue: el mismo flujo de ramas, sin CI.
