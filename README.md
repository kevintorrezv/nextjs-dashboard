# Capítulo 1: Fundamentos y Configuración Inicial

## 🎯 Objetivos
El objetivo de este capítulo fue establecer el entorno de desarrollo profesional, descargar el "Starter Kit" del curso oficial de Next.js y comprender la estructura de archivos del framework.

## 🧠 Conceptos Aprendidos

### 1. Estructura de Carpetas en Next.js (App Router)
Aprendí que Next.js tiene una estructura específica:
*   **/app**: Contiene todas las rutas, componentes y lógica de la aplicación. Es el núcleo del "App Router".
*   **/app/lib**: Contiene funciones de utilidad y datos simulados (mock data) reutilizables.
*   **/app/ui**: Contiene componentes de interfaz de usuario (como botones y formularios) ya estilizados.
*   **/public**: Almacena archivos estáticos como imágenes y fuentes que se sirven directamente.
*   **Configuración**: Archivos como `next.config.mjs` manejan la configuración del compilador y el servidor.

### 2. Ejecución del entorno
*   Comando `npm run dev`: Inicia el servidor de desarrollo en el puerto 3000. Soporta "Hot Reloading" (los cambios se ven al instante sin recargar).

## 💻 Configuración Realizada
*   Se clonó el repositorio de ejemplo usando `npx create-next-app`.
*   Se inicializó el control de versiones con Git.
*   Se creó la rama `chapter-1` para aislar el progreso de esta etapa.

## 📸 Evidencia
La aplicación corre correctamente en `localhost:3000` mostrando la página de bienvenida de "Acme Dashboard".
# Capítulo 3: Optimización de Fuentes e Imágenes

## 🧠 Conceptos Aprendidos

### 1. Optimización de Fuentes (`next/font`)
*   **Problema:** Usar fuentes externas suele causar un parpadeo en la carga (FOIT/FOUT).
*   **Solución:** Next.js descarga los archivos de fuente en el momento de la construcción (build) y los aloja junto con los otros activos estáticos.
*   **Implementación:** Usé `Inter` como fuente global en `layout.tsx` y `Lusitana` para detalles específicos.

### 2. Componente `<Image>`
*   **Problema:** Las imágenes HTML estándar no son responsivas por defecto y causan "Layout Shift" (movimiento del contenido al cargar).
*   **Solución:** El componente `<Image />` de Next.js:
    *   Redimensiona automáticamente las imágenes.
    *   Evita el layout shift reservando el espacio.
    *   Carga las imágenes de forma diferida (Lazy loading) (solo cuando entran en pantalla).
*   **Código:** Se implementó una lógica de clases CSS (`hidden` y `block`) para mostrar una imagen distinta en móvil y en escritorio.