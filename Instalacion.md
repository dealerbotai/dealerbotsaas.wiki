# Guía de Instalación 🚀

Sigue estos pasos para configurar el entorno de desarrollo local.

### Requisitos previos
* Node.js (v18+)
* pnpm (`npm install -g pnpm`)
* Docker (opcional, para Supabase local)

### Pasos
1.  **Clonar el repo:**
    ```bash
    git clone [https://github.com/dealerbotai/dealerbotsaas.git](https://github.com/dealerbotai/dealerbotsaas.git)
    cd dealerbotsaas
    ```
2.  **Instalar dependencias:**
    ```bash
    pnpm install
    ```
3.  **Variables de Entorno:**
    Crea archivos `.env` en `apps/client` y `apps/server` basados en los ejemplos provistos.
4.  **Ejecutar el proyecto:**
    ```bash
    pnpm dev
    ```

El cliente correrá en `http://localhost:5173` y el servidor en `http://localhost:3000`.