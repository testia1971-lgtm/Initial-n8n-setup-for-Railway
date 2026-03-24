# INSTRUCCIONES PARA LLM: Desplegar n8n en Railway

## CONTEXTO
El usuario necesita desplegar n8n (herramienta de automatización de workflows) en Railway.app usando la capa gratuita. Los archivos del proyecto ya están creados en el directorio actual:
- `Dockerfile` - Imagen Docker de n8n
- `railway.json` - Configuración de Railway
- `README.md` - Documentación
- `.gitignore` - Archivos a ignorar

## OBJETIVO
Ayudar al usuario a completar el despliegue de n8n en Railway en menos de 1 hora.

## ESTADO ACTUAL
- ✅ Usuario ya tiene cuenta en https://railway.app
- ✅ Archivos del proyecto creados localmente
- ❌ Código NO está en GitHub todavía
- ❌ Proyecto NO está desplegado en Railway

## PASOS QUE DEBES EJECUTAR

### PASO 1: Verificar repositorio de GitHub
Pregunta al usuario:
```
¿Ya tienes un repositorio de GitHub creado para este proyecto? 
Si sí, ¿cuál es la URL? (ejemplo: https://github.com/usuario/n8n-railway)
```

**Si NO tiene repositorio:**
- Instrúyele a crear uno en https://github.com/new
- Nombre sugerido: `n8n-railway`
- Debe ser público o privado (ambos funcionan)
- NO inicializar con README (ya existe localmente)

### PASO 2: Subir código a GitHub
Una vez tenga la URL del repositorio, ejecuta estos comandos:

```bash
cd "/mnt/d/abraham/dir IA/n8n docker public/Railway"
git init
git add .
git commit -m "Initial n8n setup for Railway"
git branch -M main
git remote add origin <URL-DEL-REPOSITORIO>
git push -u origin main
```

**IMPORTANTE:** Reemplaza `<URL-DEL-REPOSITORIO>` con la URL real que el usuario proporcione.

**Si hay errores:**
- Si dice "remote origin already exists": ejecuta `git remote remove origin` primero
- Si pide autenticación: el usuario debe usar un Personal Access Token de GitHub (no password)
- Si hay conflictos: ejecuta `git pull origin main --allow-unrelated-histories` antes del push

### PASO 3: Guiar despliegue en Railway
Proporciona estas instrucciones EXACTAS al usuario:

```
PASOS EN RAILWAY (hazlos en tu navegador en railway.app):

1. CREAR PROYECTO
   - Click en "New Project" (botón morado)
   - Selecciona "Deploy from GitHub repo"
   - Si es la primera vez, autoriza Railway a acceder a tu GitHub
   - Busca y selecciona el repositorio "n8n-railway" (o el nombre que usaste)
   - Click en el repositorio para seleccionarlo

2. ESPERAR BUILD (2-3 minutos)
   - Railway detectará automáticamente el Dockerfile
   - Verás logs de construcción en tiempo real
   - Espera a que diga "Build successful" o "Deployment successful"

3. CONFIGURAR VARIABLES DE ENTORNO
   - En tu proyecto, click en la pestaña "Variables"
   - Click en "New Variable" y agrega CADA UNA de estas:
   
   Variable 1:
   - Name: N8N_BASIC_AUTH_ACTIVE
   - Value: true
   
   Variable 2:
   - Name: N8N_BASIC_AUTH_USER
   - Value: admin
   (puedes cambiar "admin" por el usuario que prefieras)
   
   Variable 3:
   - Name: N8N_BASIC_AUTH_PASSWORD
   - Value: <CREA-UNA-CONTRASEÑA-SEGURA>
   (usa algo como: n8nSecure2026!)
   
   Variable 4:
   - Name: N8N_PORT
   - Value: 5678
   
   Variable 5:
   - Name: WEBHOOK_URL
   - Value: https://${{RAILWAY_PUBLIC_DOMAIN}}/
   (copia esto EXACTAMENTE como está, Railway lo reemplazará automáticamente)

   - Click "Add" después de cada variable
   - Railway redesplegará automáticamente después de agregar las variables

4. GENERAR DOMINIO PÚBLICO
   - Ve a la pestaña "Settings"
   - Busca la sección "Networking" o "Domains"
   - Click en "Generate Domain"
   - Railway creará una URL como: https://n8n-production-xxxx.up.railway.app
   - COPIA esta URL

5. VERIFICAR DESPLIEGUE
   - Espera 1-2 minutos después de generar el dominio
   - Abre la URL en tu navegador
   - Deberías ver la pantalla de login de n8n
   - Ingresa con el usuario y contraseña que configuraste
```

### PASO 4: Verificar funcionamiento
Pregunta al usuario:
```
¿Pudiste acceder a n8n? ¿Te aparece la pantalla de login?
```

**Si hay problemas:**
- Verifica logs en Railway: pestaña "Deployments" → click en el deployment → "View Logs"
- Errores comunes:
  - "Application failed to respond": El puerto puede estar mal configurado
  - "Build failed": Revisa los logs de build
  - "502 Bad Gateway": El servicio aún está iniciando, espera 1-2 minutos más

### PASO 5: Información adicional sobre capa gratuita
Informa al usuario:
```
LÍMITES DE LA CAPA GRATUITA DE RAILWAY:
- $5 USD de crédito mensual
- Aproximadamente 500 horas de ejecución al mes
- Si el servicio está corriendo 24/7, consumirás ~720 horas/mes
- Para optimizar: considera pausar el servicio cuando no lo uses
- Puedes ver tu uso en: Settings → Usage

PARA PAUSAR EL SERVICIO:
- En Railway, ve a tu proyecto
- Click en los 3 puntos (⋮) del servicio
- Selecciona "Pause"
- Para reactivar: click en "Resume"
```

## COMANDOS ÚTILES PARA TROUBLESHOOTING

Si necesitas verificar el estado local del repositorio:
```bash
cd "/mnt/d/abraham/dir IA/n8n docker public/Railway"
git status
git log --oneline
git remote -v
```

Si necesitas ver los archivos creados:
```bash
ls -la "/mnt/d/abraham/dir IA/n8n docker public/Railway"
cat "/mnt/d/abraham/dir IA/n8n docker public/Railway/Dockerfile"
```

## CONTENIDO DE LOS ARCHIVOS (PARA REFERENCIA)

### Dockerfile
```dockerfile
FROM n8nio/n8n:latest

WORKDIR /data

EXPOSE 5678

CMD ["n8n"]
```

### railway.json
```json
{
  "$schema": "https://railway.app/railway.schema.json",
  "build": {
    "builder": "DOCKERFILE",
    "dockerfilePath": "Dockerfile"
  },
  "deploy": {
    "startCommand": "n8n",
    "restartPolicyType": "ON_FAILURE",
    "restartPolicyMaxRetries": 10
  }
}
```

## PREGUNTAS FRECUENTES

**P: ¿Necesito tarjeta de crédito para Railway?**
R: No para la capa gratuita, pero pueden pedirla para verificación.

**P: ¿Los datos se guardan si reinicio el servicio?**
R: Railway proporciona volumen persistente automáticamente. Los workflows se guardarán.

**P: ¿Puedo usar un dominio personalizado?**
R: Sí, pero requiere plan de pago. Con la capa gratuita usas el dominio de Railway.

**P: ¿Cómo actualizo n8n a una nueva versión?**
R: Railway redesplegará automáticamente cuando hagas push de cambios. Para actualizar n8n, cambia `latest` en el Dockerfile por una versión específica o haz un nuevo deployment.

## CHECKLIST FINAL

Antes de dar por terminada la tarea, verifica:
- [ ] Código está en GitHub
- [ ] Proyecto creado en Railway
- [ ] Build completado exitosamente
- [ ] Variables de entorno configuradas (5 variables)
- [ ] Dominio público generado
- [ ] Usuario puede acceder a n8n en el navegador
- [ ] Login funciona con las credenciales configuradas

## TIEMPO ESTIMADO
- Subir a GitHub: 2-5 minutos
- Desplegar en Railway: 5-10 minutos
- Configurar variables: 3-5 minutos
- Verificación: 2-3 minutos
- **TOTAL: 15-25 minutos**

## NOTAS IMPORTANTES
- El usuario tiene prisa (necesita esto en 1 hora)
- Sé directo y eficiente
- No asumas que pasos están completos, pregunta y verifica
- Si algo falla, revisa logs inmediatamente
- Railway puede tardar 1-2 minutos en iniciar el servicio después del deployment

---
**Última actualización:** 2026-03-24
**Sistema operativo del usuario:** Linux
**Directorio de trabajo:** /mnt/d/abraham/dir IA/n8n docker public/Railway
