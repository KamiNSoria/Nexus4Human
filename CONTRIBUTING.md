# Guía de contribución

## Modelo de ramas

- `main`: código estable. **No se hace push directo**; solo recibe Pull Requests desde `dev` (o `hotfix/*`). Cada release se etiqueta con versión semántica (`v0.1.0`).
- `dev`: integración. Se permite push directo para cambios pequeños.
- Cada **fase** corresponde a una pantalla; cada **rama** a una funcionalidad de esa pantalla. Al cerrar una fase se hace el PR `dev` → `main` y se crea el tag.

### Nombre de rama

`tipo/INICIALES-descripcion`

Tipos: `feature`, `bugfix`, `hotfix`, `refactor`, `docs`, `test`, `chore`, `ci`.

Ejemplos: `feature/CN-inicio-publico`, `refactor/CN-solid-y-clean-code`.

Las ramas salen de `dev` y vuelven a `dev` por Pull Request (`hotfix` sale de `main` y vuelve a `main` y `dev`).

## Commits

- **Un solo commit por tarea o PR**, con mensaje completo.
- **Título** en Conventional Commits, en español, con las iniciales y sin espacios: las palabras se separan con guiones y las iniciales van pegadas con `/`.

  `tipo(alcance):INICIALES/palabras-con-guiones`

  Ejemplo: `feat(auth):CN/conecta-login-y-registro`

- **Cuerpo** en prosa normal: explica qué se hizo y por qué.
- Tipos: `feat`, `fix`, `docs`, `style`, `refactor`, `test`, `chore`, `build`, `ci`.
- Nunca se suben secretos (`.env`); sí se sube `.env.example`.

## Flujo

1. `git switch dev && git pull`
2. `git switch -c feature/CN-mi-funcionalidad`
3. Un commit completo y `git push -u origin feature/CN-mi-funcionalidad`
4. Pull Request hacia `dev`.
5. Al cerrar la fase: Pull Request `dev` → `main` y tag de versión.
