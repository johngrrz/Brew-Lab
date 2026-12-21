# Documento de Continuidad — Brew Lab

**Última actualización:** 21 de diciembre de 2026  
**Estado actual:** MVP+ / V1.0 Funcional — PWA Instalable (100% Offline-First)  
**Autor:** John Gutiérrez (`johngrrz`)

---

## 1. Propósito del Proyecto

**Brew Lab** es una aplicación web progresiva (PWA) diseñada para baristas y entusiastas del café de especialidad. Funciona como una calculadora de precisión y asistente interactivo en tiempo real para extracciones de métodos de filtrado manual (**Chemex**, **Hario V60** y **Kalita Wave**), con estética *Tactile Minimalism* (Obsidiana & Carbón `#121110` con acentos ámbar `#F59E0B`).

---

## 2. Reglas del Proyecto (Lectura Obligatoria)

Antes de realizar cualquier modificación, leer y respetar estrictamente [`GEMINI.md`](./GEMINI.md):
- **Estabilidad de la Interfaz:** Velar estrictamente por la estabilidad y robustez de la UI en cada cambio.
- **Cambios controlados y autorizados:** No hacer refactorizaciones arbitrarias ni cambios no solicitados que alteren funcionalidades existentes.
- **Preservación funcional:** Mantener el comportamiento esperado de cálculos, temporizador, dial y persistencia salvo solicitud explícita.

---

## 3. Estructura de Archivos del Repositorio

| Archivo | Descripción |
| :--- | :--- |
| `index.html` | Aplicación monolítica completa (HTML + CSS + JS Vanilla, ~7,450 líneas). Sin dependencias de build ni frameworks externos. |
| `manifest.json` | Web App Manifest para instalación PWA en modo `standalone` (`#121110`). |
| `sw.js` | Service Worker (`brewlab-v1.0`) con precarga del shell, estrategia *Network-First* para HTML y *Cache-First / Stale-While-Revalidate* para estáticos. |
| `icon-192.png` / `icon-512.png` | Íconos PWA oficiales (monograma `BL` sobre squircle espresso con transparencia real). |
| `apple-touch-icon.png` | Ícono optimizado (180×180 px) para iOS (Safari → Añadir a pantalla de inicio). |
| `favicon.png` | Ícono de pestaña del navegador (64×64 px). |
| `brewlab-logo.png` | Logotipo principal usado en la cabecera de la aplicación. |
| `GEMINI.md` | Reglas de desarrollo y estabilidad del proyecto. |
| `CONTINUIDAD.md` | Este documento de transferencia y contexto. |

> **Nota:** Los archivos históricos `*.bak` locales fueron excluidos del repositorio mediante `.gitignore` para mantener el historial limpio.

---

## 4. Funcionalidades Implementadas (Estado Actual)

### A. Laboratorio (`#viewLab`)
- **Selector de Método:** Chemex, Hario V60 y Kalita Wave.
  - Arranque limpio (sin método preseleccionado).
  - Al seleccionar un método, el selector se colapsa mostrando el método activo centrado (sin subrayado) con cue `Cambiar ▾`.
  - Se retiró el encabezado redundante `MÉTODO DE EXTRACCIÓN` para ganar espacio vertical.
- **Parámetros de Receta (Acordeón Colapsable):**
  - **Cálculo tridireccional exacto:** Café (g) ↔ Agua (g) ↔ Rendimiento en taza (Yield = Agua − 2 × Café) ↔ Ratio (`1:14` a `1:18`).
  - **Nivel de Tueste** (dinámico para Chemex y V60): Tueste Claro y Tueste Medio, ajustando temperatura sugerida, clics de molienda (Timemore Chestnut X Lite) y caudal.
  - **Steppers interactivos** para Molienda (clics), Temperatura (°C) y Rendimiento (g).
  - **Receta cargada activa:** Pastilla `#loadedRecipePill` alineada al centro sobre `#calibrationSummary`, mostrando si está en estado `BASE` o `MODIFICADA` (cuando el usuario cambia parámetros) con opción de desvincular.
  - **Guardado de receta:** Botón `#btnSaveLabRecipe` ubicado al final de la tarjeta de Parámetros de Receta y visible **solo cuando la tarjeta está desplegada**. Abre el modal `#recipeSaveModal` arrastrando automáticamente todos los parámetros del laboratorio.
- **Dial Analógico HUD & Temporizador:**
  - Arco de progreso temporal, pacer visual de etapa, marcadores de hitos y pesos acumulados.
  - Barra de guía (`.guidance-bar`) con textos cortos y `white-space: normal` para evitar cortes con elipsis (`...`).
  - Web Audio API para avisos de extracción y temporizador (la navegación inferior es silenciosa).
  - **Diagnóstico de Flujo Post-Extracción:** Detecta flujo rápido, óptimo o lento y propone ajuste de clics aplicable en un clic.
- **Plan de Vertidos:** Vista intercambiable entre *Pasos* (stepper interactivo en vivo) y *Tabla* completa.

### B. Recetas Guardadas & Bitácora (`#viewRecipes`)
- **Tarjetas simétricas:**
  - Barra superior con badges de método/tueste y botón de eliminar.
  - Fila de título (`.recipe-title-row`) con el nombre a la izquierda y la fecha alineada al extremo derecho.
  - Grilla uniforme de **5 columnas**: Café, Agua, Ratio, Molienda y Temp.
  - Pastilla dedicada de notas sensoriales (`.recipe-notes-pill`).
  - Etiqueta de rendimiento (`yield`) y botón de carga con ícono de matraz (`science`) y texto **`Brew It`**.
- **Genealogía de Variaciones:** Al modificar una receta cargada y volver a guardarla, se indexa como variación (`Var. 1`, `Var. 2`, ...) vinculada a la receta base, guardando un resumen automático de diferencias (`variationDiff`).

### C. Perfil (`#viewProfile`)
- Diseño simplificado:
  - **Foto de perfil:** Subida desde dispositivo con compresión automática en `<canvas>` (máx. 240px, JPEG 82%) guardada en `localStorage`, con opción de cambiar o eliminar.
  - **Nombre o Alias del Barista** (guardar y restablecer).
  - **Estadísticas reales:** Contador de extracciones completadas, cantidad de recetas guardadas y estado de almacenamiento local.

### D. Almacenamiento Local (`localStorage`)
Claves utilizadas actualmente:
- `brewlab_saved_recipes` — Array JSON de recetas base y variaciones indexadas.
- `brewlab_user_profile` — Objeto JSON `{ name, photo }`.
- `brewlab_extractions_count` — Contador numérico de extracciones completadas.

---

## 5. Cómo Retomar el Proyecto en Otro Computador

1. **Clonar el repositorio:**
   ```bash
   git clone <URL_DEL_REPOSITORIO>
   cd "Brew Lab"
   ```
2. **Probar localmente (requiere servidor HTTP local para que el Service Worker y la PWA funcionen):**
   ```bash
   # Opción A: Python 3
   python3 -m http.server 8080

   # Opción B: Node.js
   npx serve .
   ```
   Luego abrir `http://localhost:8080` en el navegador.
3. **Retomar con Antigravity / IA:**
   - Al abrir la carpeta en el nuevo equipo, indicar al asistente: *"Lee `GEMINI.md` y `CONTINUIDAD.md` para retomar el proyecto Brew Lab."*

---

## 6. Próximos Pasos Sugeridos (Roadmap)

1. **Despliegue HTTPS de la PWA:**
   - Publicar en **Firebase Hosting** (recomendado si se integrará Firebase) o **Netlify** para habilitar la instalación directa en iOS/Android.
2. **Integración con Firebase (Siguiente gran hito):**
   - **Firebase Authentication:** Inicio de sesión opcional (Google / Email) manteniendo el modo invitado local (*Offline-First*).
   - **Cloud Firestore:** Sincronización en la nube de `brewlab_saved_recipes`, `brewlab_user_profile` y estadísticas entre dispositivos, con migración automática de datos locales al iniciar sesión.
   - **Reglas de Seguridad (`firestore.rules`):** Restringir lectura/escritura por `request.auth.uid`.
3. **Compartir / Exportar Recetas:**
   - Exportación en JSON o enlace compartible por WhatsApp/URL.
