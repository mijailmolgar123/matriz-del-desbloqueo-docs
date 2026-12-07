# Despliegue y operación

## Ejecutar en local

Desde una copia del repositorio de la aplicación, usa Node.js para construir el sitio y Python para servirlo.

```sh
node scripts/build.mjs
python3 -m http.server 8765 --bind 127.0.0.1 --directory dist
```

Abre `http://127.0.0.1:8765`. Si vas a probar Google en local, registra ese origen exacto en el cliente OAuth correspondiente. Para revisar la instalación en iPhone, abre la URL HTTPS en Safari y selecciona **Compartir → Añadir a pantalla de inicio**.

## Publicar en AWS

1. Abre Amplify Hosting en `us-east-1` y selecciona la aplicación correspondiente. Para una instalación nueva, elige **GitHub** como origen en el asistente de **Deploy app**.
2. Autoriza la aplicación oficial de AWS Amplify en GitHub. Elige **Only select repositories** y selecciona solo el repositorio de la aplicación.
3. En Amplify elige el repositorio y la rama `main`. La configuración `amplify.yml` del repositorio ejecuta la compilación y establece `dist` como directorio de publicación.
4. En Amplify, configura la variable de entorno `GOOGLE_OAUTH_CLIENT_ID` con el ID público del cliente web. Revisa el origen HTTPS autorizado en Google Cloud antes de publicar en un dominio nuevo.
5. Verifica que la primera compilación termina y que la URL sirve la aplicación. Para comprobar el modo automático, sube un cambio a `main` y confirma que Amplify inicia un nuevo despliegue y que el sitio sirve la revisión.

[Conectar repositorios de GitHub](https://docs.aws.amazon.com/amplify/hosting/userguide/setting-up-GitHub-access.html) · [Configurar la compilación](https://docs.aws.amazon.com/amplify/hosting/userguide/build-settings.html)

## Configurar Google Cloud y Sheets

1. Crea o selecciona un proyecto de Google Cloud. Habilita **Google Sheets API** y **Google Drive API**.
2. Configura la identidad de la app en **Google Auth Platform**. Crea un cliente OAuth de tipo **Aplicación web**. En **Orígenes de JavaScript autorizados**, añade el origen HTTPS exacto de Amplify, sin ruta. El flujo de token en ventana emergente usa este origen.
3. Si Google Auth está en **Prueba**, añade las cuentas que usarán la sincronización a **Usuarios de prueba**.
4. En Amplify Hosting, guarda el **ID público** del cliente en la variable de entorno `GOOGLE_OAUTH_CLIENT_ID` y vuelve a desplegar la rama. El build incorpora el ID en `config.json`.
5. En el sitio publicado, toca **Google Sheets → Conectar con Google** y autoriza la cuenta prevista. La app crea el archivo **Matriz del desbloqueo** con la pestaña **Registros**. Guarda un ejemplo, abre la hoja desde la app y comprueba que aparece la fila. En otro dispositivo, conecta la misma cuenta para recuperar el registro.
6. Si Google solicita volver a conectar, repite la autorización. Mientras tanto la app guarda los cambios en el dispositivo y puede enviarlos al reconectar.

[Configurar el cliente web](https://support.google.com/cloud/answer/15549257) · [Límites de Google Sheets](https://developers.google.com/workspace/sheets/api/limits)

## Costos

| Componente | Cómo se mide |
| --- | --- |
| AWS Amplify Hosting | El cargo depende del uso del alojamiento, como almacenamiento y transferencia. Con la integración nativa se aplican además las tarifas de compilación de Amplify Hosting. Consulta la línea AWS Amplify en Cost Explorer para el importe registrado en tu cuenta. |
| API de Google Sheets | Google indica que su uso no tiene costo adicional. Se aplican cuotas de solicitudes. |

[Precios de Amplify](https://aws.amazon.com/amplify/pricing/) · [Precios y cuotas de la API de Google Sheets](https://developers.google.com/workspace/sheets/api/limits#pricing)
