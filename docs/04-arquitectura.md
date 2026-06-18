# ARS — Arquitectura y alcance (fase 1)

Instrucciones para construir. **Qué** y **bajo qué reglas**; la estructura de carpetas y el código los decide quien implementa.

---

## Principio rector

**Separar lo que se sirve de lo que se genera.**
- Lo publicado (PWA, web, PDFs, posts) son **archivos estáticos** servidos por CDN. Sin servidor, sin mantenimiento, escala lecturas solo.
- La generación es lo único con cómputo, y es a ráfagas. El **assembler es una función pura**: entra `dataset + ADN`, salen ficheros, sin estado. Dónde corre (local hoy, serverless mañana) es despliegue, no arquitectura — el mismo código vale para ambos.

---

## Decisiones de stack (no negociables)

- **Lenguaje:** Node + TypeScript.
- **Render:** Playwright (Chromium headless) convierte HTML/CSS + ADN en pantalla, PDF e imagen. Un solo motor para casi todos los outputs.
- **Store:** documento. SQLite al edge (**D1 o Turso**) o JSON en object storage. **NO Postgres + Prisma** — los datos son documentos, no hay relacional que justifique el peso ni el pooling en serverless.
- **Ficheros:** object storage (R2 o equivalente).
- **Entrega:** outputs estáticos en CDN.
- **Render pesado** (catálogo con muchas imágenes): un worker/contenedor que **duerme** entre usos. NO orquestador de jobs todavía.
- **Pocos proveedores.** Consolidar antes que best-of-breed disperso.

## ADN y módulos

- **ADN = cómo se ve, casi todo tokens** (variables CSS). Un ADN nuevo repinta todos los módulos. Variante estructural **solo** donde la estructura cambia de verdad (carrusel vs listado), hecha una vez, que el ADN selecciona.
- **Módulos = fragmentos** que reutilizan las clases del kit. **No traen estilos propios.**
- **Regla de oro:** un módulo que exige infraestructura viva debe hacerse estático-compatible (moderado, aparece en el siguiente rebuild) o no es un módulo.

---

## Alcance de la FASE 1

Construir **solo el motor de generación**. Una rebanada vertical, nuclear:

> un `dataset` JSON → un `ADN` → **UN** output renderizado por el assembler.

- Corre **en local**. Sin panel. Sin auth. Sin base de datos gestionada.
- El dataset es un JSON de ejemplo en disco; el ADN, un set de tokens; el output, uno solo (p. ej. la ficha técnica o el catálogo de una obra) renderizado a HTML y a PDF vía Playwright.
- Objetivo: probar que el bucle funciona de punta a punta y que el mismo ADN da coherencia.

## Qué NO hacer en fase 1

- NO construir los 25 outputs. Uno.
- NO el panel, NO auth, NO DB gestionada.
- NO Postgres, NO Prisma, NO Next obligatorio, NO orquestador de jobs, NO microservicios.
- NO diseñar los módulos visuales ni los ADNs por tu cuenta — esos los autora el humano en aislamiento y se entregan. Tú montas **el motor que los ensambla**, no su contenido visual.

Cuando este bucle funcione y esté verificado, se añaden outputs de uno en uno, y después el panel.
