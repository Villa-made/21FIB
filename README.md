# ActivList (21FIB)

**Reconocimiento público para acciones medioambientales reales.** Los usuarios registran una acción con una foto, una IA de visión comprueba que la evidencia sea plausible y, si se aprueba, suma puntos en un ranking público.

> Beta desarrollada por un equipo de tres personas en un hackathon de IA (octubre de 2026).

## Qué hace

- **Registrar acciones:** reciclaje (10 puntos) o recogida de residuos (20 puntos), con foto, descripción y municipio.
- **Validar con IA:** un modelo de visión evalúa la imagen y el texto. Sin aprobación no hay puntos.
- **Consultar el feed y el ranking:** son públicos y no requieren cuenta.
- **Participar:** "Me gusta" y denuncias. Los "Me gusta" no dan puntos.
- **Cuidar la privacidad:** las fotos se guardan en almacenamiento privado y se publican sin metadatos EXIF. El autor puede ocultar sus publicaciones.

La IA evalúa indicios razonables; no certifica que la acción se haya realizado.

## Tecnologías

| Capa | Tecnología |
|---|---|
| Web | React 19, TypeScript, Vite, Tailwind CSS |
| API | Supabase Edge Functions (Deno) |
| Datos | Supabase: PostgreSQL con RLS, Auth y Storage privado |
| IA | Cloudflare Workers AI (Gemma, modelo de visión) |
| Antibots | Cloudflare Turnstile |

```mermaid
flowchart LR
    U[Usuario] --> W[Web React]
    W -->|sesión| A[Supabase Auth]
    W -->|HTTPS /v1| F[Edge Function: api]
    W -->|subida de fotos| S[(Storage privado)]
    F --> D[(PostgreSQL)]
    F --> S
    F -->|foto y descripción| AI[Cloudflare Workers AI]
```

## Probarlo en local

Necesitas [Node.js](https://nodejs.org/) y npm.

```bash
git clone https://github.com/Villa-made/21FIB.git
cd 21FIB
npm install
```

### Con datos de ejemplo

Para ver el feed y el ranking sin configurar ningún servicio, crea un archivo `.env.local` con esta línea:

```bash
VITE_USE_FIXTURES=true
```

Después ejecuta `npm run dev` y abre la dirección que aparece en la terminal. El registro de usuarios y el envío de acciones necesitan el backend.

### Con el backend

1. Prepara un proyecto de Supabase siguiendo el [runbook de despliegue](docs/tasks/deploy-backend-runbook.md).
2. Copia `.env.example` a `.env.local` y rellena las tres variables `VITE_`.
3. Ejecuta `npm run dev`.

> Todo lo que empieza por `VITE_` queda visible en el navegador. No uses ese prefijo para claves secretas.

## Comandos

| Comando | Qué hace |
|---|---|
| `npm run dev` | Inicia la web en modo desarrollo |
| `npm test` | Ejecuta los tests de la web |
| `npm run build` | Comprueba los tipos y genera la versión de producción |
| `npm run lint` | Revisa el estilo del código |

Los tests de la API y de la base de datos usan [Deno](https://deno.com/):

```bash
deno test --allow-env --allow-net --allow-read --env-file=.env.test --node-modules-dir=none tests/
```

Las variables de `.env.test` están descritas en [`.env.example`](.env.example).

## Estructura

```text
src/features/            Pantallas y lógica de la web, por módulo
supabase/functions/api/  API: rutas, dominio, IA y tratamiento de imágenes
supabase/migrations/     Esquema, seguridad y funciones SQL
tests/                   Tests de API, base de datos, IA e imágenes
docs/                    Requisitos, especificaciones y diseño
```

Para profundizar: [concepto de producto](docs/ideas/product-concept.md), [arquitectura](docs/design/architecture.md) y [contratos de la API](docs/design/api-contracts.md).

## Limitaciones conocidas

- El catálogo de municipios solo cubre la provincia de Barcelona.
- La página de privacidad está pendiente.
- No hay recuperación de cuenta por correo ni panel de moderación.

## Equipo

[@Villa-made](https://github.com/Villa-made) · [@surinyach](https://github.com/surinyach) · [@JSantosSP](https://github.com/JSantosSP)
