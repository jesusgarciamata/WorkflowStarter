# WorkflowStarter

Panel web privado para seleccionar y lanzar workflows mediante webhooks. La interfaz nunca recibe las URLs ni las credenciales de los webhooks: las llamadas se realizan desde el backend.

## Configuración

1. Crea el archivo local de variables de entorno:

   ```bash
   cp .env.example .env
   ```

2. Define las credenciales del panel en `DASHBOARD_USERNAME` y `DASHBOARD_PASSWORD`. Usa una contraseña única y larga. El usuario predeterminado es `admin`.
3. Configura `WEBHOOK_USERNAME` y `WEBHOOK_PASSWORD` con las credenciales de HTTP Basic Auth de los webhooks de n8n. Deben ser distintas de las del panel.
4. En `.env` o en Coolify, configura la variable `*_WEBHOOK_URL` de cada flujo que vayas a utilizar. Para Idiomas, usa `IDIOMAS_WEBHOOK_URL`. Cada flujo debe estar publicado, aceptar GET y usar las credenciales compartidas. Si falta una URL, el panel informa del error al lanzar ese flujo.

## Coolify y Cloudflare Tunnel

1. Despliega el repositorio como Public Git con Docker Compose. Usa `/` como directorio base y `/docker-compose.coolify.yml` como archivo de Compose. Deja vacíos los dominios de Coolify y los mapeos de puertos.
2. Configura las variables de ejecución en Coolify. Los secretos se usan en el servidor. Comprueba que las contraseñas se conservan literalmente si incluyen caracteres especiales.
3. Verifica que la red Docker externa `gsus-n8n` ya existe y que tanto cloudflared como n8n están conectados a ella. Para cada URL de producción puedes sustituir únicamente el origen público por `http://n8n:5678` si ese es el alias de n8n en la red. Conserva la ruta y los parámetros de cada flujo.
4. Despliega y comprueba desde el contenedor de n8n que el panel exige autenticación. Este comando no dispara flujos.

   ```sh
   node -e "fetch('http://workflowstarter:3000/').then(r=>console.log(r.status))"
   ```

   Debe responder con `401`. Un `503` indica que falta la contraseña del panel.
5. En el túnel existente añade una aplicación publicada con el subdominio que prefieras, sin ruta, de tipo HTTP y con URL de servicio `workflowstarter:3000`. Abre el dominio con HTTPS y verifica en una ventana privada que pide credenciales. Para restringirlo a usuarios concretos también puedes aplicar Cloudflare Access.

La aplicación no necesita volumen. La configuración reside en las variables de entorno. En producción usa el archivo de Coolify para evitar abrir el puerto 3000 del servidor.

## Desarrollo con Docker Compose local

```bash
docker compose up --build -d
```

Abre `http://localhost:3000`. El navegador solicitará el usuario y la contraseña del panel mediante HTTP Basic Auth.

En producción, publica el contenedor únicamente detrás de HTTPS. Basic Auth no cifra las credenciales por sí mismo; depende de TLS para protegerlas durante el transporte.

Para detener la aplicación:

```bash
docker compose down
```

## Desarrollo local

Requiere Node.js 22.13 o posterior.

```bash
npm install
npm run dev
```

## Añadir otro workflow

Agrega una entrada en `lib/workflow-catalog.ts` con un `id` único, un nombre, un `envPrefix` y `method: 'GET'`. Declara la variable vacía en `.env.example` y configura la URL real en `.env` o en Coolify usando ese prefijo.

```dotenv
PREFIJO_WEBHOOK_URL=https://example.com/webhook
```

Para que Coolify pase la variable al contenedor, añádela también en `environment` de `docker-compose.coolify.yml`.

```yaml
PREFIJO_WEBHOOK_URL: ${PREFIJO_WEBHOOK_URL:-}
```

Todos los workflows reutilizan `WEBHOOK_USERNAME` y `WEBHOOK_PASSWORD`.

El backend acepta como máximo 20 workflows por lanzamiento, elimina identificadores duplicados y aplica un tiempo límite de 30 segundos a cada webhook.
