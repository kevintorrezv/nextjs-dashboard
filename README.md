# Capítulo 5: Navegación y Estado Activo

## 🧠 Conceptos Aprendidos

### 1. Componente `<Link>` vs etiqueta `<a>`
*   En HTML tradicional, `<a>` causa una recarga completa de la página (Full Page Refresh).
*   En Next.js, `<Link>` permite la **navegación del lado del cliente (Client-side navigation)**. JavaScript intercepta el clic y cambia solo el contenido necesario, sin recargar el navegador. Esto hace que la app se sienta instantánea.

### 2. Automatic Code Splitting (División de código)
Next.js divide el código por rutas. Al cargar la página de inicio, no carga el código de "Invoices" hasta que sea necesario. Sin embargo, cuando aparece un componente `<Link>` en pantalla, Next.js hace **prefetching** (precarga) del código de esa ruta en segundo plano.

### 3. Patrón: Active Links (Enlaces Activos)
*   Para resaltar el enlace de la página actual, necesitamos saber la URL.
*   Usamos el hook `usePathname()` de `next/navigation`.
*   **'use client':** Como `usePathname` es un hook de React, convertimos `nav-links.tsx` en un Client Component agregando `'use client'` al inicio del archivo.
*   **clsx:** Librería utilizada para aplicar clases CSS de forma condicional (si `pathname === link.href`, aplica color azul).