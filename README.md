# BetPlay Arena — Prototipo Académico UX/UI & HCI

Plataforma web **educativa e informativa** de consulta deportiva diseñada bajo principios de **Interacción Humano-Computador (HCI)** para atender tres perfiles de usuario diferenciados.

> **Aviso importante:** Este proyecto es un prototipo universitario con fines exclusivamente académicos e informativos. **No permite apuestas reales, depósitos, pagos ni transacciones económicas.**

---

## 1. Perfiles de Usuario Implementados

1. **Interfaz 1 — Usuario Novato (`#novato`):**
   - Encabezado con logotipo BetPlay Arena y mensaje de bienvenida.
   - Asistente virtual interactivo con respuestas simuladas en JavaScript.
   - Buscador en tiempo real y glosario interactivo con categorías y ejemplos.
   - Eventos deportivos destacados con guías educativas en modal.
   - Notificaciones configurables (con persistencia en `localStorage` y prueba de aviso).
   - Centro y modal de herramientas de juego responsable.

2. **Interfaz 2 — Usuario Experto (`#experto`):**
   - Barra de filtros dinámicos (Deporte, Resultado histórico, Búsqueda y Solo favoritos).
   - Comparación de equipos cara a cara con barras duales y botón de intercambio.
   - Indicadores estadísticos (KPIs) actualizados según filtros activos.
   - Gráficos de rendimiento nativos en HTML5 `<canvas>` (Líneas de 6 jornadas + Barras comparativas).
   - Historial de resultados con tabla interactiva y modal de detalle técnico.
   - Información de próximos partidos con carga directa al comparador.
   - Gestión de equipos favoritos con persistencia.
   - Panel de notificaciones de acontecimientos importantes (simulador de alertas y marcado de lectura).

3. **Interfaz 3 — Usuario Sin Experiencia (`#principiante`):**
   - Diseño espaciado de baja carga cognitiva y lenguaje cotidiano sin jerga.
   - Tutorial paso a paso (4 lecciones) con barra de progreso.
   - Explicación visual de los deportes principales (Fútbol, Baloncesto y Tenis).
   - Glosario básico interactivo con analogías cotidianas.
   - Historial de consultas automático y gestionable.
   - Asistente de orientación guiada.
   - Configuración de recordatorios y límites de tiempo con temporizador en vivo.

---

## 2. Identidad Visual (Regla 60-30-10)

| Proporción | Color | Uso principal | Códigos HEX principales |
| :--- | :--- | :--- | :--- |
| **60%** | **Naranja (Dominante)** | Encabezados, héroes, superficies cálidas, pestaña activa, botones primarios. | `#C2410C`, `#EA580C`, `#F97316`, `#FFF7ED` |
| **30%** | **Verde (Secundario)** | Indicadores deportivos, bienestar, acciones secundarias, serie B en gráficos. | `#15803D`, `#16A34A`, `#DCFCE7`, `#F0FDF4` |
| **10%** | **Rojo (Acento)** | Alertas críticas, eventos destacados, botones de reinicio/urgencia. | `#B91C1C`, `#DC2626`, `#FEE2E2` |
| **Neutros** | Blanco y grises | Tarjetas, tipografía de alto contraste (WCAG AA) y separación visual. | `#FFFFFF`, `#111827`, `#4B5563`, `#E5E7EB` |

---

## 3. Estructura del Proyecto

```text
betplay-arena/
├── index.html
├── css/
│   └── styles.css
├── js/
│   └── app.js
├── assets/
│   └── images/
│       └── logo-betplay-arena.svg
├── README.md
└── evidencias/
    ├── PLANTILLA_CAPTURAS.md
    └── LISTA_PRUEBAS_Y_EVIDENCIAS.md
```

**Dependencias externas:** Ninguna (0 librerías externas). Funciona 100% en local, sin backend, sin claves API y sin riesgo de caída de CDNs.

---

## 4. Cómo Ejecutar Localmente

1. Descarga o descomprime la carpeta `betplay-arena/`.
2. Abre `index.html` directamente en cualquier navegador moderno (Chrome, Edge, Firefox o Safari), o usa la extensión **Live Server** en VS Code.
3. Navega entre **Usuario Novato**, **Usuario Experto** y **Sin Experiencia** desde la barra superior sin recargar la página.

---

## 5. Despliegue en GitHub Pages

1. Crea un repositorio **público** en GitHub (ej. `betplay-arena`).
2. Sube el contenido interno de `betplay-arena/` asegurándote de que `index.html` quede en la **raíz** del repositorio.
3. Ingresa a **Settings → Pages**.
4. En **Build and deployment**, selecciona:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` y carpeta `/ (root)`
5. Haz clic en **Save** y espera 1–2 minutos.
6. Abre la URL pública generada (`https://<tu-usuario>.github.io/betplay-arena/`) y verifica las tres interfaces tanto en escritorio como en móvil.
