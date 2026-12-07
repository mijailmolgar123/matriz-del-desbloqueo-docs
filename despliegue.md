# Despliegue y operación

## Ejecutar en local

Desde una copia del repositorio de la aplicación, usa Node.js para construir el sitio y Python para servirlo.

```sh
node scripts/build.mjs
python3 -m http.server 8765 --bind 127.0.0.1 --directory dist
```

Abre `http://127.0.0.1:8765`. Si vas a probar Google en local, registra ese origen exacto en el cliente OAuth correspondiente. Para revisar la instalación en iPhone, abre la URL HTTPS en Safari y selecciona **Compartir → Añadir a pantalla de inicio**.

## Publicar en AWS

1. En `us-east-1`, crea una aplicación **Amplify Hosting** para sitio estático y una rama de producción `main`.
2. En IAM, configura el proveedor OIDC `token.actions.githubusercontent.com` para la audiencia `sts.amazonaws.com`. Crea un rol que confíe en esa audiencia y en el `sub` del repositorio y de `refs/heads/main`. Si GitHub usa identificadores inmutables, incluye los identificadores de propietario y repositorio que muestra su configuración OIDC.
3. Limita la política del rol a `amplify:CreateDeployment` y `amplify:StartDeployment` en la rama y sus despliegues, y a `amplify:GetJob` en los jobs de esa rama. El job necesita `id-token: write` y `contents: read` en GitHub.
4. Configura el ID de la aplicación, la región, la rama de Amplify y el ARN del rol en el workflow. El workflow construye `dist/`, empaqueta **su contenido** en el ZIP y llama a `create-deployment`, `start-deployment` y `get-job`.
5. Verifica en GitHub Actions que **Publicar en Amplify** termina correctamente y comprueba que el sitio sirve la revisión. Para volver a una versión anterior, revierte el commit en `main` y comprueba el siguiente despliegue.

[OIDC con AWS](https://docs.github.com/en/actions/how-tos/secure-your-work/security-harden-deployments/oidc-in-aws) · [Despliegue de un ZIP en Amplify](https://docs.aws.amazon.com/amplify/hosting/userguide/manual-deploys.html)

## Configurar Google Cloud y Sheets

1. Crea o selecciona un proyecto de Google Cloud. Habilita **Google Sheets API** y **Google Drive API**.
2. Configura la identidad de la app en **Google Auth Platform**. Crea un cliente OAuth de tipo **Aplicación web**. En **Orígenes de JavaScript autorizados**, añade el origen HTTPS exacto de Amplify, sin ruta. El flujo de token en ventana emergente usa este origen.
3. Si Google Auth está en **Prueba**, añade las cuentas que usarán la sincronización a **Usuarios de prueba**.
4. En el repositorio de la aplicación, guarda el **ID público** del cliente en la variable de Actions `GOOGLE_OAUTH_CLIENT_ID`. Ejecuta el workflow de publicación. El build incorpora el ID en `config.json`.
5. En el sitio publicado, toca **Google Sheets → Conectar con Google** y autoriza la cuenta prevista. La app crea el archivo **Matriz del desbloqueo** con la pestaña **Registros**. Guarda un ejemplo, abre la hoja desde la app y comprueba que aparece la fila. En otro dispositivo, conecta la misma cuenta para recuperar el registro.
6. Si Google solicita volver a conectar, repite la autorización. Mientras tanto la app guarda los cambios en el dispositivo y puede enviarlos al reconectar.

[Configurar el cliente web](https://support.google.com/cloud/answer/15549257) · [Límites de Google Sheets](https://developers.google.com/workspace/sheets/api/limits)

## Costos

| Componente | Cómo se mide |
| --- | --- |
| AWS Amplify Hosting | El cargo depende del alojamiento y el uso. La compilación de este proyecto se ejecuta en GitHub, y Amplify entrega el ZIP publicado. Consulta la línea AWS Amplify en Cost Explorer para el importe registrado en tu cuenta. |
| GitHub Actions | El runner estándar del repositorio privado consume la capacidad incluida del plan. GitHub puede cobrar el exceso de uso de acuerdo con ese plan. |
| API de Google Sheets | Google indica que su uso no tiene costo adicional. Se aplican cuotas de solicitudes. |

[Precios de Amplify](https://aws.amazon.com/amplify/pricing/) · [Facturación de GitHub Actions](https://docs.github.com/en/billing/concepts/product-billing/github-actions) · [Precios y cuotas de la API de Google Sheets](https://developers.google.com/workspace/sheets/api/limits#pricing)
