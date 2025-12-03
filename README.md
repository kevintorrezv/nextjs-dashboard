# Capítulo 4: Creación de Layouts y Páginas

## 🧠 Conceptos Aprendidos

### 1. Enrutamiento por Sistema de Archivos (File-system Routing)
Next.js utiliza las carpetas para definir las rutas de la URL.
*   Crear una carpeta `dashboard` habilita la ruta `/dashboard`.
*   Para que la ruta sea accesible, debe contener un archivo `page.tsx`.

### 2. Nested Routing (Rutas anidadas)
*   Al crear carpetas dentro de otras (ej: `/dashboard/invoices`), creamos sub-rutas automáticamente.

### 3. Layouts (`layout.tsx`)
*   Un archivo `layout.tsx` permite compartir UI (como una barra lateral) entre múltiples páginas.
*   **Beneficio:** Al navegar entre páginas hijas, el Layout **no se renderiza de nuevo**, solo se actualiza el contenido (`children`). Esto mejora el rendimiento y mantiene el estado (ej: si tuvieras un chat en el sidebar, no se desconectaría al cambiar de página).