# Operación completa · Truck Control (frontend)

Cómo levantarlo, sus variables y secretos, servicios conectados y cómo publicarlo. Vigente al **14-dic-2026**.

> **Aquí no hay secretos.** Cada variable dice *dónde vive* su valor. Nunca pegues valores reales en este archivo.

## 1. Qué es

Frontend del control administrativo de camiones; consume `truck-control-api`.

**Tecnología:** Vue 3 con Vue CLI, Jest (unitarias) y Cypress (e2e).

## 2. Levantar en tu PC

Node de Laragon (`C:\laragon\bin\nodejs\node-v24.19.0-win-x64`); si Vue CLI falla con Node 24, usar una versión anterior compatible.

```powershell
npm install
npm run serve        # desarrollo
npm run test:unit
npm run test:e2e
npm run lint
npm run build        # producción (carpeta dist/)
```

## 3. Variables de entorno y secretos

No usa archivos `.env` versionados; la dirección de la API está en el código o en variables `VUE_APP_*` de Vue CLI.

## 4. Servicios externos y accesos

| Servicio | Para qué |
|---|---|
| truck-control-api | Datos |
| GitHub | Código (`miguel-GF/truck-control-frontend`) |

## 5. Publicar

`npm run build` y subir `dist/` a un hosting estático.

## 6. Notas

- Los archivos reales `.env` / `.dev.vars` nunca se versionan; los respaldos `.zip` fechados y las bases locales tampoco.
- Sin cambios desde 2023.
