# Contador360

Práctica de Android que demuestra cómo mantener un proceso corriendo en segundo plano de forma visible para el usuario: un contador que sigue avanzando en un *foreground service* con su notificación persistente, con botones para iniciar y detener.

## Qué demuestra
- Un `Service` en primer plano (`ContadorService`) que Android no mata porque declara su trabajo con una notificación permanente.
- El permiso de notificaciones que Android 13+ exige pedir en tiempo de ejecución.
- Comunicación entre la pantalla (`MainActivity`) y el servicio.

## Cómo ejecutarlo
Clonar el repo, abrirlo en Android Studio, sincronizar Gradle y ejecutar en un emulador o dispositivo con Android 13 o superior para ver el flujo del permiso.
