# Arquitectura del Sistema 🏗️

DealerBot SaaS utiliza una arquitectura de **Monorepo** gestionada con `pnpm` para mantener el cliente y el servidor en un solo repositorio de forma eficiente.

### Estructura de Carpetas
* `apps/client`: Dashboard administrativo construido con **React + Vite + TailwindCSS**.
* `apps/server`: Backend en **Node.js** encargado de la lógica de negocio y conexiones de WhatsApp.
* `apps/landing`: Página comercial informativa.

### Comunicación
El servidor utiliza un sistema de **Workers** para aislar cada instancia de WhatsApp conectada. Esto garantiza que si una conexión falla, no afecte al resto de los usuarios de la plataforma.