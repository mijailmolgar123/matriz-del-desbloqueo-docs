# Arquitectura

El sitio es una PWA estática escrita en HTML, CSS y JavaScript. Amplify Hosting entrega los archivos por HTTPS. El navegador ejecuta el flujo de los cuatro cuadrantes y conserva el historial en `localStorage`. Google proporciona la autorización y las API para sincronizar con una hoja creada en la cuenta que conecta el usuario.

![Arquitectura de despliegue, uso y almacenamiento](assets/arquitectura.png)

## Dos flujos

### Publicación nativa

La versión actual ya está alojada en Amplify Hosting. Este flujo describe el despliegue automático una vez autorizada la conexión oficial con el repositorio.

1. La aplicación oficial de AWS Amplify en GitHub recibe acceso al repositorio privado seleccionado.
2. Un cambio en `main` inicia una compilación en Amplify Hosting. Amplify obtiene el código y ejecuta el archivo `amplify.yml` del repositorio.
3. El build comprueba la sintaxis de JavaScript, ejecuta `node scripts/build.mjs` y genera `dist/`.
4. Amplify publica los archivos desde el dominio HTTPS de la rama. El historial de compilaciones y sus logs se consultan en Amplify.

### Uso y sincronización

1. El navegador descarga la interfaz, el manifiesto instalable y el service worker. El service worker conserva una copia de los archivos de la app para abrirla sin conexión después de una primera visita.
2. Cada paso o actualización se guarda primero en el dispositivo. Los cuadrantes y el historial funcionan sin iniciar sesión.
3. Al conectar Google Sheets, Google Identity Services solicita un token OAuth con el permiso `drive.file`. El cliente está registrado para el origen del sitio. El ID del cliente es público. El token de acceso queda en memoria durante la sesión.
4. Google Drive API localiza la hoja de esta app mediante una propiedad del archivo, o crea una hoja en la cuenta elegida. Google Sheets API prepara la pestaña `Registros`, recupera el historial y agrega los eventos locales pendientes.
5. Los registros van directamente del navegador a las API de Google. El sitio alojado en AWS entrega archivos estáticos.

## Modelo de datos

Cada fila de `Registros` es un evento con un ID propio. Las actualizaciones comparten el ID del registro original. La aplicación muestra el evento más reciente de cada registro e identifica eventos repetidos por ID. Los cambios locales se conservan si la red o Google fallan. En una sesión posterior puedes reconectar la misma cuenta para enviar los pendientes.

| Campo | Qué representa |
| --- | --- |
| Evento, registro | Identificador del cambio e identificador de la tarea guardada. |
| Creado, actualizado | Fechas en UTC. |
| Cuadrante, energía, claridad | Estado elegido en la matriz. |
| Tarea, reflexión, reto pequeño | Texto de la sesión, una reflexión si aplica y la acción elegida. |
| Estado | Pendiente o hecho. |

La sincronización está pensada para uso personal. Dos dispositivos que envían el mismo evento simultáneamente pueden dejar una fila repetida en la hoja. El historial de la app la reconoce por su ID. Los encabezados forman parte del formato de sincronización.

## Decisiones

- **Hosting estático.** Permite instalar la app y ofrecer el flujo local sin gestionar servidores de aplicación ni una base de datos en AWS.
- **Integración oficial para publicar.** Amplify tiene a cargo la compilación, la publicación y los logs. El acceso de GitHub se limita al repositorio de la app y Amplify despliega la rama elegida.
- **API de Sheets desde el navegador.** Esta ruta usa un solo consentimiento de Google y acceso por archivo. Apps Script es otra forma de hacer integraciones con Sheets y requeriría definir cómo autorizar las llamadas de la PWA a ese script.
- **Historial local con sincronización opcional.** Permite usar la app sin una cuenta de Google y recuperar registros en otro dispositivo después de conectar la misma cuenta. Los datos locales dependen del almacenamiento del navegador.

Referencias: [Iconos AWS](https://aws.amazon.com/architecture/icons/), [identidad de GitHub](https://brand.github.com/foundations/logo), [marcas de producto de Google](https://about.google/brand-resource-center/products-and-services/), [modelo OAuth para navegador](https://developers.google.com/identity/oauth2/web/guides/use-token-model), [permisos de Google Sheets](https://developers.google.com/workspace/sheets/api/scopes).
