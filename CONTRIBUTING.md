# Guía de contribución

## Modelo de ramas

- `main`: código estable. **No se hace push directo**; solo recibe Pull Requests desde `dev` (o `hotfix/*`). Cada release se etiqueta (`v0.1.0`, semver).
- `dev`: integración. Se permite push directo para cambios pequeños.
- Ramas de trabajo, creadas desde `dev` y fusionadas de vuelta a `dev`:
  - `feature/<descripcion>` nueva funcionalidad
  - `fix/<descripcion>` corrección de errores
  - `docs/<descripcion>` documentación
  - `chore/<descripcion>` mantenimiento
  - `hotfix/<descripcion>` urgencias en producción (desde `main`, vuelve a `main` y `dev`)

## Commits (Conventional Commits)

`tipo(alcance opcional): descripción en imperativo`

Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `build`, `ci`.

Ejemplo: `feat(inventario): descontar stock por FEFO`

Reglas: commits pequeños y atómicos; un cambio lógico por commit; nunca subir secretos (`.env`).

## Flujo

1. `git switch dev && git pull`
2. `git switch -c feature/mi-cambio`
3. Commits atómicos y `git push -u origin feature/mi-cambio`
4. Pull Request hacia `dev`.
5. Para publicar: Pull Request `dev` → `main`, y tag de versión.
