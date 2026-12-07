# Matriz del desbloqueo

Una aplicación web instalable que ayuda a elegir el siguiente paso cuando te sientes estancado. Funciona en el navegador y se puede añadir a la pantalla de inicio del iPhone desde Safari. La matriz está inspirada en el [video de Daniel Bonifazz](https://www.tiktok.com/@danielbonifazz/video/7716576408629202182).

[Usar la aplicación](https://main.d2452lrnqb9dhn.amplifyapp.com/) · [Arquitectura](arquitectura.md) · [Despliegue y operación](despliegue.md)

[![Diagrama de arquitectura con los límites de GitHub, AWS, el navegador y Google](assets/arquitectura.png)](assets/arquitectura.svg)

**Estado del despliegue.** El sitio publicado está activo en Amplify Hosting. El repositorio tiene la configuración de compilación nativa y la conexión oficial con GitHub está pendiente de autorización. El diagrama muestra el flujo una vez conectado.

## Qué hace

| Estado | Energía | Claridad | Paso |
| --- | --- | --- | --- |
| Confusión | Alta | Baja | Ganar claridad mediante una acción como escribir, investigar o conversar. |
| Miedo | Alta | Alta | Reducir el reto a una acción pequeña que puedas ejecutar. |
| Saturación | Baja | Baja | Revisar qué quitar o posponer y definir una sola prioridad antes de delegar. |
| Fatiga | Baja | Alta | Elegir una actividad que te devuelva energía. |

Después de completar un paso preparatorio, puedes reevaluar la misma tarea. Si sigues con poca claridad o energía, puedes elegir el cuadrante que corresponda. El historial se guarda en el dispositivo. La sincronización con una hoja de Google se activa desde la aplicación con autorización explícita de la cuenta.

Este repositorio contiene la documentación pública del proyecto. El código que publica la aplicación reside en su propio repositorio privado. Las entradas del historial y las hojas de cálculo son privadas.
