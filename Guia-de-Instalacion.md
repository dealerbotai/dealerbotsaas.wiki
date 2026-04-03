# Guía de Instalación para Desarrolladores 🚀

Sigue estos pasos para levantar el entorno local en menos de 5 minutos.

### Requisitos Previos
* **Node.js** (Versión 18 o superior)
* **pnpm** (`npm install -g pnpm`)

### Configuración Paso a Paso
1.  **Clonar el repositorio:**
    ```bash
    git clone [https://github.com/dealerbotai/dealerbotsaas.git](https://github.com/dealerbotai/dealerbotsaas.git)
    cd dealerbotsaas
    ```
2.  **Instalar dependencias:**
    ```bash
    pnpm install
    ```
3.  **Configurar Variables de Entorno:**
    Copia los archivos `.env.example` a `.env` tanto en la carpeta `client` como en `server` y añade tus credenciales de Supabase y APIs de IA.
4.  **Ejecutar en Desarrollo:**
    ```bash
    pnpm dev
    ```

El Dashboard estará disponible en `http://localhost:5173`.