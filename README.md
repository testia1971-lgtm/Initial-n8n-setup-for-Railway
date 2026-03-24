# n8n en Railway

## Despliegue Rápido

1. Ve a [railway.app](https://railway.app) y crea una cuenta
2. Haz clic en "New Project" → "Deploy from GitHub repo"
3. Conecta este repositorio
4. Railway detectará automáticamente el Dockerfile

## Variables de Entorno Requeridas

Configura estas variables en Railway:

- `N8N_BASIC_AUTH_ACTIVE=true`
- `N8N_BASIC_AUTH_USER=<tu-usuario>`
- `N8N_BASIC_AUTH_PASSWORD=<tu-contraseña>`
- `WEBHOOK_URL=https://<tu-app>.railway.app/`
- `N8N_PORT=5678`

## Opcional (para persistencia)

- `N8N_ENCRYPTION_KEY=<genera-una-clave-segura>`

## Acceso

Una vez desplegado, accede a: `https://<tu-app>.railway.app`
