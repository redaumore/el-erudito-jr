# El Erudito Jr.

Juego educativo de preguntas y desafíos para estudiantes de 6.º grado de primaria en Argentina. Elegí un mazo, resolvé una consigna y recibí una devolución inmediata.

## Mazo de desafíos

| Mazo | Desafío |
| --- | --- |
| Asociación | Relacionar conceptos de dos columnas. |
| Secuencia | Ordenar elementos según un criterio. |
| Aproximación | Estimar un valor numérico. |
| En Común | Encontrar qué característica comparten varios elementos. |

La aplicación también incluye un banco de preguntas, estadísticas por categoría, sonidos y un generador de consignas con Gemini. Si no configurás una clave de Gemini, el generador utiliza plantillas incluidas.

## Empezar

### Requisitos

- Node.js y npm.

### Instalación

Desde la raíz del proyecto:

```bash
npm install
```

### Desarrollo local

La interfaz necesita conocer la dirección de la API. Creá `frontend/.env.local` con:

```env
VITE_API_URL=http://localhost:3001
```

Abrí dos terminales, ambas en la raíz del proyecto:

```bash
npm run dev:backend
```

```bash
npm run dev:frontend
```

La API estará disponible en `http://localhost:3001/api`. Vite mostrará en la terminal la dirección local de la interfaz.

### Compilar y probar

```bash
npm run build
npm test
```

## Generación de preguntas

Para habilitar la generación con Gemini, configurá `GEMINI_API_KEY` en `backend/.env` o como variable de entorno del servidor. Sin esa variable, se utilizan plantillas locales.

Las preguntas generadas se agregan al banco en memoria y no se conservan cuando se reinicia el servidor.

## API

Las rutas tienen el prefijo `/api`:

| Método | Ruta | Descripción |
| --- | --- | --- |
| `GET` | `/questions` | Listar preguntas; acepta el filtro opcional `?category=sequence`. |
| `GET` | `/questions/:id` | Obtener una pregunta por identificador. |
| `GET` | `/questions/random?category=sequence` | Obtener una pregunta aleatoria de una categoría. |
| `GET` | `/questions/stats` | Consultar estadísticas del banco. |
| `POST` | `/evaluation/check` | Evaluar una respuesta. |
| `POST` | `/generator/generate` | Generar e incorporar preguntas al banco. |

## Tecnologías

- **Frontend:** React, TypeScript y Vite.
- **Backend:** NestJS y TypeScript.
- **Despliegue:** configuración de Vercel en la raíz y en `backend/`.

## Estructura

```text
frontend/   Interfaz y componentes de juego
backend/    API, evaluación y banco de preguntas
api/        Adaptador de la API para Vercel
```
