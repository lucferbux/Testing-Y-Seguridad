# AGENTS.md · Testing-Y-Seguridad

Guía para agentes de código. `CLAUDE.md` solo importa este fichero: edita este.

## Qué es

La documentación del módulo Testing y Seguridad (Docusaurus 3), publicada en https://testing-y-seguridad.netlify.app/.

## Estructura

- `docs/sesion-0N/`: una carpeta por sesión
- `static/`: recursos

## Comandos

```bash
npm ci
npm run start
npm run build
```

## Reglas

- Es material docente: prima que se entienda. No refactorices ni cambies de librería sin que se pida.
- `main` es el punto de partida de los alumnos y `final_version`, la solución. No mezcles la solución en `main`; los `TODO` son enunciados, no tareas pendientes.
- Dependencias: usa `npm ci` y sube siempre el `package-lock.json`. Dependabot agrupa las actualizaciones menores y las de seguridad; las mayores se revisan a mano.
- Antes de dar algo por hecho, ejecuta `lint` y `build` donde existan.
