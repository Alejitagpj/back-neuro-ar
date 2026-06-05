# NeuroAR — Diagnóstico del backend e integración con el frontend

> Documento de arranque para continuar el trabajo en una sesión local.
> Generado el 2026-06-05. Rama de trabajo: `claude/epic-planck-maayY`.

---

## 1. Contexto

**NeuroAR** es una web que convierte informes neuropsicológicos validados en una
experiencia conversacional guiada por IA generativa ("co-piloto del informe"),
con audiencia dual: **Familia** (lenguaje cálido) y **Profesional** (clínico).

El proyecto vive en **dos repositorios separados**:

| Repo | Qué es | Estado |
|---|---|---|
| `Alejitagpj/NeuroAr` → carpeta `Archivo/neuroar-web/` | **Frontend** Next.js 14 (App Router), React 18, TS, Tailwind 3, Framer Motion, react-three-fiber, Vercel AI SDK (`@ai-sdk/anthropic`, `claude-haiku-4-5-20251001`) | Build limpio, 5 rutas a 200. Datos **hardcodeados** en `lib/reports.ts` (3 informes). Chat vía `app/api/chat/route.ts`. Sin desplegar la buena. |
| `alejitagpj/back-neuro-ar` (**este repo**) | **Backend** Laravel (Sanctum + Scribe) de gestión clínico-administrativa | CRUD de pacientes/entidades. **No tiene nada conversacional ni de informes todavía.** |

Decisión tomada: **conectar ambos** — el backend Laravel debe pasar a ser la API
real del frontend, reemplazando los datos hardcodeados de `lib/reports.ts`.

---

## 2. Estado real de este backend (`back-neuro-ar`)

Arquitectura modular en `app/Http/Modules/<Modulo>/{Controller,Model,Service}`.
Rutas auto-cargadas por `glob()` desde `routes/<Modulo>/*.php` dentro de `routes/api.php`.
Autenticación con **Laravel Sanctum** (tokens). Documentación de API con **Scribe** (`.scribe/`).

### Módulos existentes
`Adjuntos`, `CategoriasAdjuntos`, `Departamentos`, `Dependencias`, `Empresas`,
`Estados`, `Municipios`, `Oficios`, `Pacientes`, `Paises`, `Permisos`, `Roles`,
`Sedes`, `TipoAdjuntos`, `TipoDocumentos`, `TipoUsuarios`.

### Modelo de datos relevante
- **`pacientes`**: `user_id, nombres, apellidos, fecha_nacimiento, oficio_id, genero,
  lateralidad_dominante, municipio_id, tipo_documento_id, empresa_id, estatura,
  estado_id, usa_lentes, sede_id, dependencia_id, pais`. → Demografía pura.
- **`adjuntos`**: `nombre, ruta, user_registra_id, paciente_id, tipo_adjuntos_id`.
  → Archivos subidos por paciente (PDFs etc.), categorizados.

### Lo que NO existe (hay que crearlo)
- ❌ Modelo de **informe neuropsicológico** (dominios, puntajes, percentiles,
  posición en la curva normal, citas de evidencia, síntesis).
- ❌ Endpoint de **chat IA** (no hay ninguna referencia a `anthropic`/`claude`/IA).
- ❌ `config/cors.php` (necesario para que el frontend consuma la API).
- ❌ `ANTHROPIC_API_KEY` en `.env.example`.

**Conclusión:** "conectar ambos" implica desarrollo **nuevo**, no cablear lo que ya
hay. El backend hoy es administrativo; le falta toda la capa de informes + IA.

---

## 3. Contrato de datos que espera el frontend

> ⚠️ Verificar contra `Archivo/neuroar-web/lib/reports.ts` en el repo del frontend.
> Esta es la forma inferida a partir del resumen del wizard (6 dominios, curva
> normal, citas de evidencia, modo dual). Ajustar nombres de campos al abrir ese archivo.

```ts
type Audience = "familia" | "profesional";

interface Report {
  id: string;
  paciente: { nombre: string; edad: number; /* ... */ };
  resumen: { familia: string; profesional: string };   // síntesis dual
  dominios: Domain[];                                    // 6 dominios
}

interface Domain {
  id: string;
  nombre: string;                 // p.ej. "Atención", "Memoria"...
  puntaje: number;                // score estandarizado
  percentil: number;              // posición en curva normal
  interpretacion: { familia: string; profesional: string };
  evidencia: string;              // cita textual del informe (grounding)
  esFortaleza: boolean;           // para orden adaptativo por audiencia
}
```

El **orden adaptativo** lo decide el frontend (familia = fortalezas primero;
profesional = áreas bajas primero), así que el backend solo necesita entregar los
dominios con `puntaje`/`percentil`/`esFortaleza`.

---

## 4. Plan de integración (backend)

### Fase A — Capa de informes (datos)
1. **Migraciones** nuevas:
   - `informes`: `id, paciente_id (FK), fecha, resumen_familia (text),
     resumen_profesional (text), timestamps, deleted_at`.
   - `dominios` (catálogo) o `informe_dominios` (resultados): `id, informe_id (FK),
     dominio (string|FK catálogo), puntaje (float), percentil (float),
     interpretacion_familia (text), interpretacion_profesional (text),
     evidencia (text), es_fortaleza (bool)`.
2. **Módulo `Informes`** siguiendo el patrón existente
   (`app/Http/Modules/Informes/{Controller,Model,Service}` + `routes/Informes/informes.php`).
3. **Endpoints**:
   - `GET /api/informes` → lista (mini-radar / selector de 3 informes).
   - `GET /api/informes/{id}` → informe completo con dominios anidados (forma del §3).
4. **Seeder** con los 3 informes que hoy están hardcodeados en `lib/reports.ts`
   (copiar 1:1 para que la demo sea idéntica). Esto es lo que hace que "conectar
   ambos" no rompa la demo.

### Fase B — Chat IA (corazón del entregable)
Decidir **dónde vive el proxy a Anthropic**:
- **Opción 1 (recomendada para velocidad de hackatón):** dejar el chat en el
  frontend (`app/api/chat/route.ts` ya existe), y que el frontend obtenga el
  contexto del informe desde la API Laravel. Menos cambios.
- **Opción 2 (más "conectado"):** mover el proxy a Laravel
  (`POST /api/chat`), con la `ANTHROPIC_API_KEY` solo en el servidor Laravel.
  Requiere streaming (SSE) desde PHP, más fricción.

**Fallback grounded (imprescindible para que la demo nunca se vea rota):** si no
hay API key o falla la llamada, responder con texto del propio informe (sin
alucinar). Vive donde viva el proxy.

### Fase C — Infra
1. `config/cors.php` permitiendo el origen del frontend (dominio Vercel/Railway).
2. `ANTHROPIC_API_KEY` en `.env.example` (si el chat se mueve a Laravel).
3. Regenerar docs Scribe (`php artisan scribe:generate`) tras añadir endpoints.

---

## 5. Decisiones pendientes (resolver al arrancar local)

1. **Dónde vive el chat IA**: frontend (Opción 1) vs. Laravel (Opción 2).
2. **Modelo de informes**: ¿catálogo de dominios reutilizable o resultados planos
   por informe? (afecta migraciones).
3. **Auth**: ¿los endpoints de informes van detrás de Sanctum o públicos para la
   demo? (los de pacientes ya usan `auth:sanctum`).
4. **Deploy**: el frontend hoy no está desplegado; Railway sirve la carpeta vieja
   `NeuroAr/`. Definir hosting del backend (Railway/otro) y apuntar el frontend a
   esa URL vía variable de entorno.

---

## 6. Cómo continuar en sesión local

```bash
git clone https://github.com/alejitagpj/back-neuro-ar.git
cd back-neuro-ar
git checkout claude/epic-planck-maayY

# Backend Laravel
composer install
cp .env.example .env && php artisan key:generate
# configurar DB (mysql: back_neuro_ar) en .env
php artisan migrate
php artisan serve

# Frontend (repo aparte)
git clone https://github.com/Alejitagpj/NeuroAr.git
cd NeuroAr/Archivo/neuroar-web
npm install
# crear .env.local con ANTHROPIC_API_KEY y la URL del backend
npm run dev
```

> Los archivos `Archivo/docs/` (01-PLAN, 02-WIREFRAME, 03-EVALUACION-INNOVACION,
> 04-DECISIONES) están en el repo **del frontend**, no en este.
