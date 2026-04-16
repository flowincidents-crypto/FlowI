# FlowI

User: Generación de Prototipo "FlowIncidentsI"
Rol del Desarrollador:
"Busco un desarrollador full-stack senior experto en Next.js 14+ (App Router), TypeScript, Tailwind CSS, y la integración de las APIs de OpenAI y Google Generative AI (Gemini). Necesito crear un prototipo para un hackathon llamado 'K-Bridge AI'."

1. OBJETIVO
Crear una SPA (Single Page Application) protegida por una pantalla de login que transforme logs técnicos desordenados en artículos estandarizados de Knowledge Base (KB) siguiendo el estándar KCS, permitiendo elegir entre el motor de OpenAI (gpt-4o) y Google (Gemini 1.5 Pro) mediante un switch dinámico.

2. ESPECIFICACIONES TÉCNICAS
Framework: Next.js 14+ con TypeScript.

Estilo: Tailwind CSS con estética "Modern Enterprise Dark".

Paleta: Fondo Slate-950, tarjetas en Slate-900, bordes en Slate-800.

Acentos Dinámicos: Si se selecciona OpenAI, usar Emerald-500. Si se selecciona Gemini, usar Blue-500.

Iconos: Lucide React.

Autenticación: Pantalla /login con validación de dominio @company.com y credenciales hardcoded para la demo. Ruta /dashboard protegida por middleware.

3. ESTRUCTURA DE LA INTERFAZ (Dashboard)
Header: Logo "K-Bridge AI", un Toggle Switch estilizado para cambiar entre proveedores de IA, y botón de Logout.

Layout de Dos Columnas:

Izquierda (Input): Textarea amplio con fuente Monospace (JetBrains Mono) para pegar logs o descripciones rápidas.

Centro: Botón "Generar Artículo" con efecto de gradiente animado y un loader de pulso mientras procesa.

Derecha (Output): Visor de Markdown profesional en una tarjeta con efecto de glassmorphism. Incluir botones para "Copiar al portapapeles".

4. LÓGICA DE IA (Prompt Engineering & System Role)
Configura el endpoint /api/generate para que ambos modelos reciban el siguiente System Prompt estricto:

Rol: Actúa como un Ingeniero de Documentación Técnica Senior.
Reglas de Fidelidad:

No inventes información: Si la causa raíz o un paso no está en el texto original, marca el campo como '[Pendiente de confirmar]'.

Integridad de Comandos: Copia comandos de terminal (grep, systemctl, rm, etc.) exactamente como aparecen. No corrijas sintaxis técnica.

Seguridad: Anonimiza automáticamente IPs, contraseñas y tokens sustituyéndolos por [REDACTED_SECRET].

Tono: Profesional, instructivo y directo.

Estructura del Artículo (Markdown):

[Título Descriptivo]
🔍 Síntomas
🧠 Análisis de Causa Raíz
🛠️ Pasos para la Resolución
✅ Validación
Ejemplo de referencia (Few-Shot):
Input: 'El servidor web tiraba 502. Entré, vi que el disco estaba full. Borré archivos en /tmp y reinicié nginx. Funcionó.'
Output: > # Recuperación de Error 502 en Servidor Web

🔍 Síntomas: El sitio web devuelve un error de puerta de enlace incorrecta (502).
🧠 Análisis de Causa Raíz: Almacenamiento local lleno en el servidor, impidiendo la escritura de logs y el funcionamiento del servicio.
🛠️ Pasos para la Resolución:
Limpieza de archivos temporales: rm -rf /tmp/*.

Reinicio del servicio: systemctl restart nginx.

✅ Validación: Verificar disponibilidad del sitio y espacio libre con df -h.
5. TAREAS DE IMPLEMENTACIÓN
Layout & Middleware: Configurar la protección de rutas y el tema oscuro profundo.

API Handler: Crear una ruta que gestione ambas bibliotecas (openai y @google/generative-ai) basándose en el parámetro provider.

UI Effects: Implementar transiciones suaves de color de acento cuando el usuario cambie el switch de IA (de verde a azul).

Markdown Rendering: Usar react-markdown para mostrar la salida de forma elegante.

Proporciona el código completo, modularizado y funcional, listo para conectar las variables de entorno OPENAI_API_KEY y GEMINI_API_KEY.

Cuando el usuario ingrese una incidencia y se guarde en memoria, la aplicación deberá buscar la solución en la base de conocimientos, en caso que se encuentre la solución en la base de conocimientos, esta solución se deberá mostrar al usuario, en caso que la solución no exista en la base de conocimientos, entonces la aplicación deberá hacer la búsqueda de la solución usando la IA y debe listar 3 soluciones sencillas para que el usuario quien levanto la incidencia las pueda aplicar antes que el incidente sea asignado al área de soporte.
Considerar que es una DEMO y por cuestiones de licencias y eficiencia y sencillez utilizar archivos Json para guardar incidencias y base de conocimientos.

Y apoyame a generar un prompt complementario con la siguiente foto:

GitHub Copilot: Entiendo que necesitas un prototipo completo llamado *FlowIncidents* para el hackathon K-Bridge AI. Veo la foto adjunta que muestra un dashboard de control de incidencias

## 📌 PROMPT COMPLEMENTARIO - FlowIncidents Dashboard

markdown
# FlowIncidents - Prompt de Generación Complementario

## Contexto Visual
Se requiere que el dashboard de FlowIncidents replique e integre los elementos visuales del sistema de 
"Control de Incidencias" proporcionado, manteniendo la estética "Modern Enterprise Dark" y funcionalidad IA.

## Estructura de Panel Principal (Dashboard Mejorado)

### 1. ZONA DE ESTADÍSTICAS (Top)
- **Card 1**: Total de Incidencias (número grande + tendencia)
- **Card 2**: Incidencias Activas (En Proceso + Sin Empezar)
- **Card 3**: Tasa de Resolución (% de Cerrado)
- **Card 4**: Incidencias Críticas (con icono de alerta)

Para cada tarjeta:
- Fondo: slate-900/50 con borde slate-800
- Acento dinámico: Emerald-500 (OpenAI) | Blue-500 (Gemini)
- Número principal en tamaño 2xl bold
- Subtítulo en slate-400 pequeño

### 2. FILTROS Y CONTROLES (Secundario)
Fila de 4 componentes:

**Filtro Prioridad** (Pills multiselect):
- Alta (bg-red-900/30, border-red-800, text-red-300)
- Media (bg-yellow-900/30, border-yellow-800, text-yellow-300)
- Baja (bg-blue-900/30, border-blue-800, text-blue-300)

**Filtro Estado** (Pills multiselect):
- Cerrado (bg-green-900/30, text-green-300)
- En Proceso (bg-amber-900/30, text-amber-300)
- Bloqueado (bg-purple-900/30, text-purple-300)
- Sin Empezar (bg-gray-900/30, text-gray-300)

**Selector de Columnas**: Dropdown para mostrar/ocultar columnas de tabla

**Exportar Reporte**: Botón para descargar incidencias en CSV/JSON

### 3. TABLA DE INCIDENCIAS (Centro)
Columnas (sorteable por clic):
| # | Incidencia/Problema | Prioridad/Impacto | Fecha Apertura | Creado por | Asignado a | Solución KB | Fecha Resolución | Estado |

**Estilos de Prioridad**:
- Alta → fondo rojo suave, ícono ⚠️
- Media → fondo amarillo suave, ícono ⚡
- Baja → fondo azul suave, ícono ℹ️

**Estilos de Estado**:
- Cerrado → ✅ Verde (slate-800 fondo)
- En Proceso → 🔄 Amarillo (slate-800 fondo)
- Bloqueado → 🔒 Rojo (slate-800 fondo)
- Sin Empezar → ⭕ Gris (slate-800 fondo)

**Interactividad**:
- Click en fila → Abre sidePanel derecho con detalles
- Hover → Destaca fila con borde slate-700
- Drag & Drop → Cambiar estado arrastrando entre columnas (Kanban view alternativo)

### 4. PANEL LATERAL DERECHO (Detalles de Incidencia)
Al hacer click en una fila, mostrar:


┌─────────────────────────────────┐
│ Incidencia #12345               │ [Cerrar X]
├─────────────────────────────────┤
│ INFORMACIÓN GENERAL             │
├─────────────────────────────────┤
│ • Prioridad: Media              │
│ • Estado: En Proceso            │
│ • Asignado a: Juan García       │
│ • Creado: 15/04/2026 10:30 AM   │
│ • Última actualización: Hace 2h │
├─────────────────────────────────┤
│ DESCRIPCIÓN ORIGINAL            │
├─────────────────────────────────┤
│ [Log/descripción en monospace]  │
├─────────────────────────────────┤
│ SOLUCIONES DISPONIBLES          │
├─────────────────────────────────┤
│ 🟢 Solución KB #987             │ [Aplicar]
│    "Recuperación de Error 502"  │
│                                 │
│ 💡 Solución Sugerida 1          │ [Copiar]
│    "Reinicia el servicio..."    │
│                                 │
│ 💡 Solución Sugerida 2          │ [Copiar]
│ 💡 Solución Sugerida 3          │ [Copiar]
├─────────────────────────────────┤
│ HISTORIAL DE CAMBIOS            │
├─────────────────────────────────┤
│ 📝 Juan García cambió de estado │
│    Hace 2h: Sin Empezar → En... │
│                                 │
│ 🤖 IA generó 3 soluciones       │
│    Hace 4h mediante Gemini 1.5  │
├─────────────────────────────────┤
│ [Marcar como Resuelto] [Comentar]
└─────────────────────────────────┘


### 5. GRÁFICAS (Carrusel Inferior - Opcional)
**Gráfica 1 - Distribución Prioridades** (Pie Chart):
- Alta: 25% (rojo)
- Media: 50% (amarillo)
- Baja: 25% (azul)

**Gráfica 2 - Tendencia de Incidencias** (Line Chart):
- Eje X: Últimos 7 días
- Eje Y: Cantidad de incidencias
- Línea 1: Creadas (slate-400)
- Línea 2: Resueltas (emerald-400)

**Gráfica 3 - Tiempo Promedio de Resolución** (Bar Chart):
- Por quién (Juan, Oscar, Richard, etc.)
- Barras en color de acento dinámico

---

## 2. LÓGICA DE FLUJO MEJORADA

### Flujo 1: Usuario reporta incidencia

1. Usuario paste log → "Buscar Solución"
2. Sistema busca en KB
   ├─ ✅ ENCONTRADA: Mostrar solución KB + opción "Marcar como resuelto"
   └─ ❌ NO ENCONTRADA: 
       ├─ Generar 3 sugerencias IA
       ├─ Guardar incidencia en tabla
       ├─ Estado: "Sin Empezar"
       └─ Botón: "Elevar a Soporte" (asigna a random operator)


### Flujo 2: Operador toma la incidencia

1. Operador selecciona incidencia en tabla
2. Cambia estado: "Sin Empezar" → "En Proceso"
3. Aplica una solución (KB o IA)
4. Valida si funciona
   ├─ ✅ Sí: Estado → "Cerrado" + Fecha Resolución
   └─ ❌ No: Pasa a "Bloqueado" + Requiere escalación


---

## 3. CAMPOS DE DATOS (JSON Schema)

### Incidencia:
json
{
  "id": "INC-2026-00512",
  "description": "El servidor web tiraba 502. Entré...",
  "priority": "Alta|Media|Baja",
  "status": "Sin Empezar|En Proceso|Cerrado|Bloqueado",
  "impact": "Alto|Medio|Bajo",
  "createdBy": "demo@company.com",
  "assignedTo": "Juan García",
  "createdAt": "2026-04-15T10:30:00Z",
  "resolvedAt": null | "2026-04-15T14:45:00Z",
  "kbSolutionId": null | 987,
  "appliedSolution": "Solución Sugerida 1",
  "provider": "openai|gemini",
  "tags": ["502", "nginx", "server"],
  "comments": []
}


### Historial de Cambios:
json
{
  "id": "HIS-001",
  "incidentId": "INC-2026-00512",
  "actor": "Juan García",
  "action": "Cambio de estado",
  "oldValue": "Sin Empezar",
  "newValue": "En Proceso",
  "timestamp": "2026-04-15T11:00:00Z"
}


---

## 4. CAMBIOS DINÁMICOS DE COLOR (Accent Flow)

Al cambiar proveedor IA en Header Toggle:

OpenAI (Emerald):
├─ Botón "Generar KB" → Gradient emerald-500 to emerald-600
├─ Pills activos → border-emerald-500, text-emerald-400
├─ Estadísticas → accent-emerald-500
└─ Gráficas → líneas en emerald

Gemini (Blue):
├─ Botón "Generar KB" → Gradient blue-500 to blue-600
├─ Pills activos → border-blue-500, text-blue-400
├─ Estadísticas → accent-blue-500
└─ Gráficas → líneas en blue

TRANSICIÓN: animation-all duration-300 ease-in-out


---

## 5. RESPONSIVENESS
- **Desktop** (≥1024px): 4 columnas de stats + tabla full
- **Tablet** (768px-1023px): 2 columnas stats + tabla con scroll
- **Mobile** (<768px): 1 columna stats + card view de incidencias

---

## 6. CONFIGURACIÓN DE MARKDOWN (ReactMarkdown)
Para renderizar artículos KB y soluciones:


* Headings (h1-h3): text-white, font-bold, colores de acento
* Código inline: bg-slate-800, border-slate-700, font-mono
* Bloques de código: Pre con scroll, números de línea opcionales
* Listas: Viñetas en color de acento, indentación 1rem
* Énfasis (**/):font-semibold text-slate-100
* Links: text-[acento]-400, underline en hover


---

## 7. KEYBOARD SHORTCUTS (Ayuda)
- `Ctrl + N` → Nueva incidencia
- `Ctrl + K` → Generar KB desde selección
- `Ctrl + F` → Buscar incidencia (CMD+F en Mac)
- `ESC` → Cerrar panel lateral
- `Enter` → Aplicar filtro

---

## 8. NOTIFICACIONES TOAST
Se disparan en:
- ✅ Incidencia marcada como resuelta
- 💡 Nuevas soluciones generadas
- ⚠️ Incidente bloqueado (requiere escalación)
- 📋 Contenido copiado al portapapeles

Estilo: Posición bottom-right, Emerald para éxito, Red para errores, Blue para info.

---

## Resumen de Elementos UI Nuevos:
✅ Tarjetas de estadísticas  
✅ Filtros con pills multiselect  
✅ Tabla de incidencias sorteable  
✅ Panel lateral derecho (sidePanel)  
✅ Gráficas de tendencia  
✅ Historial de cambios  
✅ Kanban alternativo (drag & drop)  
✅ Sistema de notificaciones toast  
✅ Keyboard shortcuts  
✅ Búsqueda global  
✅ Exportar reportes  

---

## Notas Técnicas:
- Usa `zustand` para state management global
- `react-hot-toast` para notificaciones
- `lucide-react` para íconos adicionales
- Data binding con JSON, sin base de datos
- Todas las transiciones con `transition-all duration-300`

