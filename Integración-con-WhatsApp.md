# Gestión de WhatsApp (Baileys) 📱

DealerBot utiliza la librería **Baileys** para interactuar con WhatsApp Web sin necesidad de la API oficial de Meta, permitiendo mayor flexibilidad para los comercios.

### Persistencia de Sesiones
A diferencia de otros bots, DealerBot guarda las credenciales de conexión directamente en **Supabase**. Esto permite que:
1. El servidor sea "sin estado" (stateless).
2. Las sesiones no se pierdan al reiniciar el servidor.
3. Se puedan escalar múltiples instancias de bots simultáneamente.

### Comandos de Prueba
Para probar el bot una vez vinculado, puedes enviar estos mensajes desde otro número:
* `inicio`: Despierta al bot y muestra el saludo inicial.
* `venta`: Inicia el flujo de selección de productos del catálogo.