# Curso de Astro 5.0 - Libros de Desarrollo

![Astro](https://img.shields.io/badge/Astro-0C151C?style=for-the-badge&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-38B2AC?style=for-the-badge&logo=tailwind-css&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-007ACC?style=for-the-badge&logo=typescript&logoColor=white)
![Zod](https://img.shields.io/badge/Zod-3068b7?style=for-the-badge&logo=zod&logoColor=white)

Este proyecto es una aplicación web moderna construida con Astro. Se trata de una página de "libros de desarrollo" creada desde cero, diseñada para integrar y aprender las características avanzadas del framework.

## Puntos clave cubiertos en el proyecto

- **Content Collections:** Gestión eficiente de datos (libros) mediante colecciones tipadas con Zod y la nueva Content Layer API.
- **View Transitions:** Implementación de animaciones fluidas al navegar entre páginas (usando `<ClientRouter />`).
- **Server Islands:** Uso de esta funcionalidad estrella para renderizar partes dinámicas en el servidor, manteniendo el resto del sitio estático.
- **Integraciones:** Configuración de Tailwind CSS v4 y el plugin Typography para mejorar el estilo de los contenidos.
- **Variables de Entorno:** Gestión segura de configuraciones en el servidor usando `astro:env`.

## 📁 Estructura del Proyecto

```text
/
├── public/                 # Archivos estáticos (imágenes, favicon, fuentes)
├── src/
│   ├── components/         # Componentes reutilizables de UI (ej. AmazonLogo.astro)
│   ├── content/
│   │   └── books/          # Archivos Markdown (.md) con el contenido de cada libro
│   ├── layouts/            # Plantillas maestras (Layout.astro con ClientRouter)
│   ├── pages/
│   │   ├── book/
│   │   │   └── [id].astro  # Ruta dinámica (SSR/SSG) para mostrar un libro
│   │   └── index.astro     # Página principal con el catálogo de libros
│   ├── styles/
│   │   └── global.css      # CSS global y directivas de Tailwind v4 (@plugin)
│   └── content.config.ts   # Esquemas de validación Zod y loaders (Glob)
├── .env                    # Variables de entorno locales
├── astro.config.mjs        # Configuración principal de Astro y validación astro:env
└── package.json            # Dependencias y scripts
```

## 🚀 Guía de Instalación

1. Clona este repositorio en tu máquina local.
2. Asegúrate de tener **Node.js** instalado.
3. Instala todas las dependencias requeridas abriendo la terminal en la raíz del proyecto y ejecutando:

```bash
npm install
```

## 💻 Ejecución Rápida

Para iniciar el entorno de desarrollo y ver los cambios en tiempo real (generalmente en `http://localhost:4321`):

```bash
npm run dev
```

Para generar la versión optimizada y lista para producción (los archivos finales se crearán en la carpeta `dist/`):

```bash
npm run build
```

---

*Este recurso es ideal si buscas aprender cómo combinar un rendimiento estático ultra rápido con capacidades dinámicas mediante el uso de Server Islands.*