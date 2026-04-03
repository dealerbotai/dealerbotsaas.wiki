# Base de Datos y Seguridad (Supabase) 🔒

### Row Level Security (RLS)
La seguridad es prioridad. Cada tabla en PostgreSQL tiene políticas de **RLS** activadas. 
* **Aislamiento de Tiendas:** Un usuario solo puede leer/escribir productos y pedidos vinculados a su identificador de tienda (`store_id`).

### Migraciones
Si necesitas realizar cambios en la estructura de la base de datos, debes crear un archivo `.sql` en:
`apps/client/src/supabase/migrations/`

Esto asegura que todos los desarrolladores tengan la misma estructura de tablas y funciones.