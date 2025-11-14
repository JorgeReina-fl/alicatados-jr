# Alicatados JR - Página Web Corporativa

Este repositorio contiene los archivos de producción del sitio web para **Alicatados JR**, una empresa de reformas en Elche (Alicante) especializada en la transformación de cocinas y baños.

El objetivo principal de este proyecto es establecer una presencia online sólida y profesional que posicione a la empresa como líder en el mercado local, atrayendo clientes a través de una excelente experiencia de usuario y una estrategia de SEO local avanzada.

## 📜 Descripción del Proyecto

La página web es una **One-Page Application (SPA)** moderna y de alto rendimiento. Está diseñada para mostrar de manera efectiva los servicios de la empresa, su portafolio de proyectos ("antes y después") y facilitar el contacto para la solicitud de presupuestos.

Se ha implementado una estrategia de SEO técnico y de contenido muy específica, basada en un análisis de mercado, para competir por los primeros puestos en las búsquedas locales de Google para términos como "reformas de baños en Elche" o "reformas de cocinas Elche".

### ✨ Características Principales

- **Diseño Moderno y Responsivo:** Experiencia de usuario fluida en cualquier dispositivo (móvil, tablet, escritorio).
- **SEO Local Avanzado:** Implementación de metadatos optimizados y **Schema (JSON-LD)** del tipo `GeneralContractor` para maximizar la visibilidad en el "Local Pack" de Google.
- **Alto Rendimiento:** Construida con herramientas modernas para garantizar tiempos de carga rápidos.
- **Foco en la Conversión:** Diseño orientado a que el usuario solicite un presupuesto de forma clara y sencilla.

## 🛠️ Arquitectura y Stack Tecnológico

Este proyecto es una **Single Page Application (SPA)** construida con las siguientes tecnologías:

- **Framework Frontend:** **React**. Permite crear una interfaz de usuario interactiva y modular.
- **Herramienta de Build:** **Vite**. Proporciona un entorno de desarrollo ultrarrápido y empaqueta el código para producción de manera altamente optimizada.
- **Enrutamiento (Routing):** **React Router DOM**. Gestiona la navegación del lado del cliente, permitiendo una experiencia de navegación fluida sin recargar la página.
- **Estructura de Archivos:** El código fuente (no incluido en este directorio) se estructura en componentes, páginas y servicios. El directorio `public_html` contiene únicamente los **archivos estáticos de producción**, listos para ser desplegados.

## 🚀 Despliegue (Hosting)

El sitio está diseñado para ser desplegado en cualquier plataforma de **hosting estático** moderna, como **Render**, Vercel o Netlify.

**Configuración Crítica para el Despliegue:**
Para que el enrutamiento de la SPA funcione correctamente, es indispensable configurar una **regla de reescritura (Rewrite Rule)** en el proveedor de hosting:

- **Origen (Source):** `/*`
- **Destino (Destination):** `/index.html`

Esta configuración asegura que cualquier petición a una URL específica sea gestionada por `index.html`, permitiendo que React Router tome el control.
