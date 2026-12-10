# Lista de Pruebas Funcionales y Evidencias — BetPlay Arena

## A. Pruebas Funcionales (Checklist de Verificación)

| # | Módulo | Acción a probar | Resultado esperado | Estado |
| :-: | :--- | :--- | :--- | :-: |
| 1 | Navegación SPA | Clic en pestañas *Novato*, *Experto* y *Sin Experiencia*. | Cambia de vista sin recargar, actualiza estado activo y muestra toast. | [ ] |
| 2 | Accesibilidad | Clic en botón `A+` y botón `♿`; navegar con `Tab` y cerrar modal con `Esc`. | Aumenta tamaño de fuente, abre modal HCI, foco visible en todos los controles. | [ ] |
| 3 | Novato · Asistente | Clic en chips rápidos y envío de pregunta escrita (ej. "¿Qué es hándicap?"). | El asistente responde con explicación educativa coherente y se registra en historial. | [ ] |
| 4 | Novato · Glosario | Escribir "cuota" en buscador y cambiar selector de categoría. | Filtra tarjetas en tiempo real y actualiza contador de resultados. | [ ] |
| 5 | Novato · Eventos y Notifs | Clic en "Ver guía educativa", cambiar toggles, clic en "Guardar" y "Probar aviso". | Abre modal informativo, guarda en `localStorage` y muestra toast de prueba. | [ ] |
| 6 | Experto · Comparador | Cambiar Equipo A/B y hacer clic en "Intercambiar". | Barras duales y ambos gráficos `<canvas>` se actualizan al instante. | [ ] |
| 7 | Experto · Filtros y Tabla | Filtrar por deporte, resultado, texto o "Solo favoritos"; clic en "Ver detalle". | KPIs y tabla se recalculan dinámicamente; "Ver detalle" abre modal técnico. | [ ] |
| 8 | Experto · Favoritos y Alertas | Marcar/desmarcar estrellas ⭐; clic en "+ Simular alerta" y "Marcar leídas". | Persisten favoritos, se añade alerta en rojo (10%) y se actualiza contador. | [ ] |
| 9 | Sin Experiencia · Tutorial | Avanzar y retroceder por los 4 pasos y tocar indicadores numerados. | Actualiza barra de progreso (25%→100%) y felicita al finalizar. | [ ] |
| 10 | Sin Experiencia · Deportes y Glosario | Cambiar entre Fútbol/Baloncesto/Tenis y abrir tarjetas del glosario básico. | Muestra analogías cotidianas y agrega entradas al Historial de Consultas. | [ ] |
| 11 | Sin Experiencia · Temporizador | Elegir límite (15/30/45/60 min), guardar, iniciar, pausar y reiniciar. | Cuenta regresiva en tiempo real con avisos de estado y pausa saludable. | [ ] |
| 12 | Responsive y Consola | Probar en 390px, 768px y 1280px; abrir DevTools Console. | Sin scroll horizontal no deseado, menú móvil funcional y 0 errores en consola. | [ ] |

## B. Lista de Evidencias a Entregar
1. Archivo comprimido `betplay-arena.zip` con la estructura completa de carpetas.
2. Enlace al repositorio público de GitHub.
3. Enlace público funcionando en GitHub Pages (`https://<usuario>.github.io/betplay-arena/`).
4. Carpeta `evidencias/` con las 10 capturas documentadas según `PLANTILLA_CAPTURAS.md`.
5. Tabla de autoevaluación según la rúbrica universitaria.
