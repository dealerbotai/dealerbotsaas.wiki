# Gestión de WhatsApp (Baileys) 📱

DealerBot utiliza la librería **Baileys** para la conexión con WhatsApp Web.

### Persistencia de Sesiones
Las sesiones se almacenan en la base de datos (Supabase) a través de migraciones específicas (`whatsapp_persistence.sql`). Esto permite que el bot no pierda la conexión si el servidor se reinicia.

### Comandos Disponibles
* `vincular`: Genera el código QR para conectar una nueva instancia.
* `inicio`: Mensaje de bienvenida del bot.
* `venta`: Inicia el flujo de catálogo.