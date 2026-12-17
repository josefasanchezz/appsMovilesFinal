# Gestión móvil de oportunidades y activaciones corporativas

## Nombre de la aplicación

**Gestión de Oportunidades y Activaciones Corporativas**

Aplicación móvil desarrollada para facilitar el registro, seguimiento y administración de oportunidades comerciales y activaciones corporativas.

## Integrantes del equipo

- Vinc Gonzalez
- Josefa Sánchez
  
**Repositorio GitHub:**
https://github.com/josefasanchezz/appsMovilesFinal

**Trello:**
https://trello.com/b/5pC6b2TI

## Funcionalidades

La aplicación cuenta con las siguientes funcionalidades:

- **Inicio de sesión:** permite ingresar al sistema mediante usuario y contraseña.
- **Roles de usuario:** cuenta con los perfiles de Ejecutivo Comercial y Supervisor Comercial.
- **Registro de oportunidades:** permite registrar eventos, fechas, comunas, organizaciones, contactos, público esperado y prioridades.
- **Gestión de oportunidades:** permite consultar, buscar y filtrar oportunidades registradas.
- **Seguimiento comercial:** permite registrar gestiones realizadas, observaciones, propuestas enviadas y próximas acciones.
- **Control de estados:** permite actualizar el estado de cada oportunidad durante su proceso comercial.
- **Historial de cambios:** registra automáticamente las acciones realizadas sobre cada oportunidad.
- **Gestión de activaciones:** permite registrar condiciones de participación, espacio, fecha, costos, requisitos, responsables y evidencias.
- **Registro de resultados:** permite guardar resultados, observaciones, impacto y evaluación de las activaciones.
- **Trabajo sin conexión:** dispone de información ficticia local cuando no existe conexión a internet.

## Tecnologías utilizadas

- Kotlin: lenguaje de programación.
- Android Studio: entorno de desarrollo.
- Jetpack Compose: creación de interfaces.
- Room: almacenamiento de información local.
- MVVM: arquitectura de organización del proyecto.
- Retrofit: conexión con servicios externos.
- Gson: conversión de respuestas JSON.

## Endpoints utilizados

### Endpoint externo

Se utiliza la API pública JSONPlaceholder para obtener información de prueba que posteriormente se transforma en eventos ficticios dentro de la aplicación.

**Endpoint utilizado:**

| Método | Endpoint | Descripción |
|---|---|---|
| GET | /posts | Obtiene publicaciones de prueba que se utilizan para generar eventos ficticios. |

### Endpoints propios

La aplicación móvil utiliza Room como mecanismo de almacenamiento local y no presenta endpoints REST propios implementados en el código entregado.

Si el proyecto cuenta con microservicios desarrollados por separado, se deben agregar aquí sus respectivas rutas, métodos HTTP y descripciones.

Ejemplo de formato:

| Método | Endpoint | Descripción |
|---|---|---|
| GET | /api/oportunidades | Consultar oportunidades. |
| POST | /api/oportunidades | Registrar una oportunidad. |
| PUT | /api/oportunidades/{id} | Actualizar una oportunidad. |
| DELETE | /api/oportunidades/{id} | Eliminar una oportunidad. |

## Instrucciones para ejecutar el proyecto

Para ejecutar la aplicación se deben seguir los siguientes pasos:

1. Descargar o clonar el repositorio del proyecto.
2. Abrir Android Studio.
3. Seleccionar la opción Open y buscar la carpeta del proyecto.
4. Esperar a que finalice la sincronización de Gradle.
5. Conectar un dispositivo Android o iniciar un emulador.
6. Presionar el botón Run para ejecutar la aplicación.

**Requisitos:**
- Android Studio Koala o superior.
- Android SDK 34.
- Dispositivo o emulador con Android 7.0 (API 24) o superior.
- Conexión a internet para utilizar el servicio externo de eventos.

### Usuarios de prueba

| Usuario | Contraseña | Rol |
|---|---|---|
| ejecutivo | 1234 | Ejecutivo Comercial |
| ejecutivo2 | 1234 | Ejecutivo Comercial |
| supervisor | 1234 | Supervisor Comercial |

## Código fuente

El proyecto debe incluir el código fuente de la aplicación móvil y de los microservicios desarrollados.

### Aplicación móvil

El código fuente de Android se encuentra organizado de la siguiente manera:

- `data/`: contiene los modelos, entidades Room, base de datos, repositorio y configuración de red.
- `vm/`: contiene los ViewModels encargados de gestionar la lógica de la aplicación.
- `ui/`: contiene las pantallas y componentes visuales desarrollados con Jetpack Compose.
- `MainActivity.kt`: actividad principal de la aplicación.
- `App.kt`: inicialización de la aplicación.
