# Proyecto final: verificación facial

## Descripción

El proyecto consiste en una aplicación móvil híbrida (una aplicación que combina una pantalla hecha con tecnología web y funciones propias del teléfono Android). Utiliza Ionic y Angular (herramientas para construir las pantallas), Capacitor (el puente entre esas pantallas y Android) y AWS (servicios disponibles por Internet). Con estas herramientas se realiza una prueba de vida y se comparan dos fotografías de un rostro.

La prueba de vida (una revisión para detectar si hay una persona real frente a la cámara) ayuda a distinguir una persona de una imagen o presentación falsa. Después, la aplicación compara la fotografía obtenida durante la prueba con la fotografía guardada en el perfil del usuario. La comparación se hace con Amazon Rekognition (el servicio de AWS que analiza las imágenes). La prueba de vida produce un resultado probabilístico (una estimación, no una certeza) y no garantiza por sí sola la identidad de una persona (Amazon Web Services [AWS], s. f.-a).

La aplicación tiene un formulario de inicio de sesión y un botón llamado **Verificar con rostro**. En el código actual son flujos separados: el formulario no inicia sesión mediante la verificación facial.

## Servicios utilizados

- **Amazon Rekognition:** servicio que analiza imágenes para realizar la prueba de vida y comparar rostros.
- **AWS Lambda:** ejecuta funciones (pequeños programas que realizan tareas sin que el desarrollador administre un servidor dedicado). Las tres funciones crean la sesión, obtienen el resultado y comparan las imágenes.
- **Amazon Cognito:** proporciona una identidad y credenciales temporales (permisos válidos por un tiempo limitado) para que la aplicación pueda utilizar AWS.
- **AWS Amplify:** biblioteca (conjunto de herramientas de programación) utilizada en Android para configurar Cognito y mostrar el detector de Face Liveness (pantalla que guía al usuario en la prueba de vida).
- **Backend de perfiles:** parte de la aplicación que atiende solicitudes y consulta los datos guardados. Su API (forma de solicitar y recibir información por Internet) entrega la fotografía registrada del usuario.

## Funcionamiento general

1. El usuario presiona **Verificar con rostro**.
2. La aplicación llama a la primera Lambda para obtener un identificador de sesión (un código que distingue esa prueba de las demás).
3. La aplicación abre el detector de Face Liveness en Android.
4. El usuario sigue las instrucciones mostradas en pantalla y realiza la prueba.
5. La aplicación envía el identificador de sesión a la segunda Lambda para obtener el resultado y la imagen de referencia (una fotografía tomada durante la prueba).
6. La aplicación consulta el backend para obtener la fotografía del perfil del usuario 1.
7. La aplicación envía ambas fotografías a la tercera Lambda.
8. La tercera Lambda compara los rostros y devuelve el resultado. La aplicación muestra el mensaje correspondiente.

## Configuración en AWS

Los siguientes pasos describen los recursos y la configuración utilizados por el proyecto.

### Regiones utilizadas

Las URLs (direcciones web) de las funciones Lambda y el Identity Pool (grupo de identidades que permite obtener permisos temporales) de Cognito están configurados en `us-east-2`. Una región es una zona donde AWS ofrece sus servicios. El código de las tres Lambdas utiliza Rekognition en `us-east-1`, y la aplicación también envía `us-east-1` al detector.

La sesión (cada intento de prueba de vida) debe crearse, utilizarse y consultarse en la misma región de Rekognition. La región de la URL de Lambda puede ser diferente, porque la función llama a Rekognition mediante el SDK (un conjunto de herramientas que permite al código comunicarse con AWS).

### Funciones Lambda

AWS Lambda permite ejecutar código sin administrar directamente un servidor (AWS, s. f.-c). Cada función de este proyecto recibe una solicitud HTTP (un mensaje enviado por Internet), ejecuta una acción de Rekognition y devuelve una respuesta (el resultado de esa solicitud).

El código local (los archivos guardados en la computadora) está en las carpetas `Lambdas/getSessionId`, `Lambdas/getSessionResults` y `Lambdas/compareFaces`. Cada carpeta contiene un `index.js` (el archivo que recibe la solicitud), una carpeta `services` con la llamada a Rekognition, una carpeta `utils` para preparar la respuesta y un `package.json` que indica la dependencia (herramienta adicional que necesita el programa) del SDK de AWS.

Para configurar o revisar las funciones en AWS:

1. Ingresar a la consola de AWS (la página web donde se administran los servicios) y seleccionar la región `us-east-2`.
2. Buscar el servicio **Lambda** y abrir la lista de funciones.
3. Localizar las tres funciones correspondientes a las URLs indicadas más adelante. Para una instalación nueva, crear una función de Node.js por cada carpeta.
4. En cada función, cargar su código y las dependencias necesarias. Si se utiliza un archivo ZIP (una carpeta de archivos comprimidos), `index.js`, `services`, `utils` y `node_modules` deben quedar en la raíz del ZIP (el primer nivel, sin otra carpeta encima). El controlador (la parte que AWS ejecuta al recibir la solicitud) debe apuntar a `index.handler`.
5. Revisar el rol de ejecución (el conjunto de permisos de la función) en **Configuration > Permissions** (configuración y permisos). El rol necesita permisos de CloudWatch Logs (donde se guardan registros de ejecución) y el permiso de Rekognition correspondiente:
   - Creación de sesión: `rekognition:CreateFaceLivenessSession`.
   - Consulta de resultados: `rekognition:GetFaceLivenessSessionResults`.
   - Comparación de imágenes: `rekognition:CompareFaces`.
6. Revisar la sección **Function URL** (la dirección web de la función) de cada función y comprobar que coincida con la utilizada por la aplicación.
7. Revisar la autorización (quién puede acceder) y CORS (las reglas que permiten solicitudes desde una página web) de cada URL. La aplicación envía solicitudes sin firmar y sin token explícito (sin añadir una credencial de acceso en la solicitud), por lo que AWS debe permitir el acceso previsto. Una URL pública puede ser utilizada por terceros; no se debe habilitar sin revisar los riesgos y permisos.
8. Guardar y desplegar (publicar en AWS) cualquier cambio en la función. Luego realizar las pruebas indicadas en este documento.

Las funciones de comparación y consulta responden a solicitudes `OPTIONS` (una pregunta previa del navegador para saber si puede enviar la solicitud). También se deben revisar los encabezados (datos adicionales que acompañan la respuesta) y los orígenes permitidos (las direcciones web autorizadas), especialmente si se prueba desde un navegador.

En la consola se muestran las tres funciones, configuradas con Node.js 24.x (véase la figura 1).

**Figura 1**

*Lista de funciones Lambda*

![Lista de funciones Lambda](img/0_lambdas.png)

### Primera Lambda: crear la sesión

La primera función llama a `CreateFaceLivenessSession` (la operación que crea un intento de prueba de vida) mediante el SDK de AWS. Rekognition devuelve un identificador llamado `sessionId` (el código de la prueba). La respuesta del código local es una cadena JSON (un texto en un formato que los programas pueden intercambiar); la aplicación también acepta una respuesta que contenga el campo `sessionId`.

Código local: `Lambdas/getSessionId/index.js` y `Lambdas/getSessionId/services/rekognition.js` (véase la figura 2).

**Figura 2**

*Función getSessionId en AWS*

![Función getSessionId en AWS](img/1_Lambda_getSessionId.png)

### Segunda Lambda: obtener el resultado

La segunda función recibe el `sessionId` y llama a `GetFaceLivenessSessionResults` (la operación que consulta el resultado). Devuelve el estado de la sesión (en qué etapa se encuentra), el nivel de confianza (una estimación del resultado de la prueba de vida) y la imagen de referencia en Base64 (una forma de representar una imagen como texto para enviarla).

El código local devuelve un mensaje de texto en `referenceImageBase64` cuando no encuentra la imagen. Por lo tanto, antes de usar la respuesta se debe verificar que la sesión esté completada y que realmente se haya recibido una imagen.

Código local: `Lambdas/getSessionResults/index.js` y `Lambdas/getSessionResults/services/rekognition.js` (véase la figura 3).

**Figura 3**

*Función getSessionResults en AWS*

![Función getSessionResults en AWS](img/3_Lambdas_getSessionResults.png)

### Tercera Lambda: comparar los rostros

La tercera función recibe dos imágenes en Base64. Después llama a `CompareFaces` (la operación que compara rostros) de Rekognition y devuelve `isMatch` (si coinciden o no), `similarity` (el porcentaje de semejanza) y un mensaje.

En el código local el umbral mínimo de similitud (el porcentaje mínimo para considerar una coincidencia) está configurado en 80 %. Si Rekognition encuentra una coincidencia que alcanza ese umbral, la función responde con `isMatch: true` (sí coinciden).

Código local: `Lambdas/compareFaces/index.js` y `Lambdas/compareFaces/services/rekognition.js` (véase la figura 4).

**Figura 4**

*Función compareFaces en AWS*

![Función compareFaces en AWS](img/5_Lambda_compareFaces.png)

### Cognito y Amplify

Un Identity Pool de Cognito permite obtener credenciales temporales de AWS para identidades autenticadas (personas que iniciaron sesión) o invitadas (personas que no iniciaron sesión) (AWS, s. f.-b). En este proyecto la configuración del pool está en `android/app/src/main/res/raw/amplifyconfiguration.json`, con región `us-east-2`.

Para revisar la configuración:

1. En la consola de AWS, abrir **Amazon Cognito** en `us-east-2`.
2. Abrir **Identity pools** (grupos de identidades) y localizar el pool que corresponde al `PoolId` (código del grupo) del archivo de configuración de Android.
3. Revisar si el pool permite identidades no autenticadas (invitados) y cuál es el rol de IAM asociado (la lista de permisos para esos invitados). El proyecto no muestra un inicio de sesión explícito con Cognito antes de ejecutar el detector.
4. Revisar que el rol utilizado tenga el permiso `rekognition:StartFaceLivenessSession` (permiso para iniciar la prueba de vida) y que la configuración de confianza (quién puede usar el rol) y los permisos sean adecuados para el pool y la región utilizada.
5. Verificar que el `PoolId` y la región del archivo Android correspondan al pool de la cuenta.

El plugin nativo (la pieza de código de Android que conecta la aplicación con la función facial) inicializa `AWSCognitoAuthPlugin` y configura Amplify. No se encontró una llamada a `signIn` (iniciar sesión) en el flujo facial. La configuración de `USER_SRP_AUTH` (una opción relacionada con el inicio de sesión) en el archivo no demuestra por sí sola que el usuario haya iniciado sesión.

La configuración de Amplify está dentro del proyecto Android: `build.gradle` incluye las bibliotecas de Liveness y Cognito, `amplifyconfiguration.json` contiene los datos del Identity Pool y `FaceLivenessPlugin.kt` inicializa Amplify (lo deja listo para utilizarse). `LivenessActivity.kt` utiliza `FaceLivenessDetector` (la pantalla del detector) para mostrar la prueba. Este uso de las bibliotecas no requiere por sí mismo crear una aplicación en la consola de AWS Amplify.

En `android/app/build.gradle` se declaran las dependencias de Face Liveness y autenticación con Cognito. La siguiente imagen muestra un fragmento generado a partir del archivo local (véase la figura 5):

**Figura 5**

*Dependencias de Amplify en Android*

![Dependencias de Amplify en Android](img/amplify_dependencias_android.png)

En el archivo de configuración de Android se indica el Identity Pool y su región (véase la figura 6):

**Figura 6**

*Configuración de Amplify en Android*

![Configuración de Amplify en Android](img/practica2_amplify_config.png)

El Identity Pool configurado en la aplicación aparece en la consola de Cognito (véase la figura 7):

**Figura 7**

*Identity Pool en Cognito*

![Identity Pool en Cognito](img/0_cognito.png)

La pestaña **User access** muestra el acceso de invitado activo y el acceso autenticado inactivo. El rol de invitado asociado es `dasarrollo_movil_unauth` (véase la figura 8).

**Figura 8**

*Acceso de invitado del Identity Pool*

![Acceso de invitado del Identity Pool](img/1_cognito.png)

En IAM (el servicio de AWS que administra permisos) se muestran las políticas asociadas al rol (las reglas que definen lo que puede hacer), incluida una política en línea llamada `StartFaceLiveness`. La captura muestra el nombre de la política, pero no sus acciones; para confirmar el permiso es necesario abrirla (véase la figura 9).

**Figura 9**

*Políticas del rol de invitado en IAM*

![Políticas del rol de invitado en IAM](img/0_Roles.png)

La siguiente captura muestra el resumen de la política administrada de Cognito asociada al mismo rol (véase la figura 10):

**Figura 10**

*Política de Cognito en IAM*

![Política de Cognito en IAM](img/0_IAMRole.png)

## URLs y pruebas de las Lambdas

Estas son las URLs (direcciones web) configuradas en `src/app/services/verificacion-facial.service.ts`. Los comandos muestran cómo probar los servicios con `curl` (una herramienta de terminal para enviar solicitudes por Internet); las capturas presentan los resultados observados en Postman (una aplicación para enviar esas solicitudes y ver sus respuestas).

En cada prueba se indica el método HTTP (la acción que se solicita): `GET` se utiliza para pedir información y `POST` para enviar datos. El cuerpo o *body* es el contenido enviado con una solicitud. Para probar en Postman, se selecciona el método, se pega la URL y, cuando se necesita enviar datos, se utiliza **Body > raw > JSON** antes de presionar **Send**.

### 1. Crear sesión

URL:

```text
https://z7x5f3gxwk5fo54d57h5dj3vu40dmnmz.lambda-url.us-east-2.on.aws/
```

Solicitud:

```bash
curl -i -X GET \
  'https://z7x5f3gxwk5fo54d57h5dj3vu40dmnmz.lambda-url.us-east-2.on.aws/' \
  -H 'Accept: application/json'
```

La respuesta esperada del código local es una cadena JSON:

```json
"identificador-de-sesion"
```

El identificador sirve para iniciar y consultar esa misma prueba de vida. La aplicación normalmente solicita su propia sesión al presionar el botón.

En la prueba de Postman se obtuvo una respuesta `200 OK` (la solicitud fue atendida correctamente) con el identificador de sesión (véase la figura 11).

**Figura 11**

*Prueba de getSessionId en Postman*

![Prueba de getSessionId en Postman](img/2_Lambda_getSessionId_test.png)

### 2. Obtener resultado de la sesión

URL:

```text
https://g5fknbtkojh5ev32sitjvslbwa0qxgmy.lambda-url.us-east-2.on.aws/
```

Para una prueba completa se necesita el identificador de una sesión que ya haya terminado la prueba de vida. Una sesión creada con el comando anterior no se completa por sí sola; debe usarse ese mismo identificador en el detector. Para probar con el flujo actual de la app, obtener el identificador de una prueba completada desde los registros autorizados, sin compartirlos públicamente.

Solicitud: reemplazar `SESSION_ID_REAL` por el identificador de esa sesión.

```bash
curl -i -X POST \
  'https://g5fknbtkojh5ev32sitjvslbwa0qxgmy.lambda-url.us-east-2.on.aws/' \
  -H 'Content-Type: application/json' \
  -d '{"sessionId":"SESSION_ID_REAL"}'
```

Ejemplo de la estructura de respuesta (la forma en que el resultado presenta sus datos):

```json
{
  "confidence": 99.0,
  "status": "SUCCEEDED",
  "referenceImageBase64": "IMAGEN_EN_BASE64"
}
```

Los valores son ilustrativos. `SUCCEEDED` significa que la prueba terminó correctamente; `confidence` indica el nivel de confianza y `referenceImageBase64` contiene la imagen cuando está disponible. No se deben publicar la imagen facial ni el identificador de sesión en capturas o documentos públicos.

En la captura de Postman la solicitud devuelve `200 OK`, pero la sesión aparece en estado `CREATED` (creada, pero todavía no completada). Por eso aún no se encontró nivel de confianza ni imagen de referencia: esta captura no demuestra una prueba de vida completada (véase la figura 12).

**Figura 12**

*Prueba de getSessionResults en Postman*

![Prueba de getSessionResults en Postman](img/4_Lambda_getSessionResults_test.png)

### 3. Comparar dos imágenes

URL:

```text
https://fldpbsvh25yo2eftlcfuwi7mgy0csxdv.lambda-url.us-east-2.on.aws/
```

La solicitud necesita una imagen de la prueba de vida y una imagen de perfil, ambas en Base64. Crear localmente un archivo llamado `solicitud.json`, fuera del repositorio, con la siguiente estructura y sustituir los marcadores por las imágenes reales de una persona que haya autorizado la prueba:

```json
{
  "sourceImageBase64": "BASE64_DE_LA_PRUEBA",
  "targetImageBase64": "BASE64_DE_LA_FOTO_DE_PERFIL"
}
```

Solicitud:

```bash
curl -i -X POST \
  'https://fldpbsvh25yo2eftlcfuwi7mgy0csxdv.lambda-url.us-east-2.on.aws/' \
  -H 'Content-Type: application/json' \
  --data-binary @solicitud.json
```

Ejemplo de respuesta:

```json
{
  "isMatch": true,
  "similarity": 97.5,
  "message": "Rostros coinciden exitosamente"
}
```

Los valores dependen de las imágenes utilizadas. El archivo de prueba contiene información facial, por lo que no se debe subir al repositorio y debe eliminarse cuando ya no se necesite.

En la prueba de Postman la función devolvió `200 OK`, `isMatch: true` (sí se encontró una coincidencia) y una similitud de 100 para las imágenes utilizadas en esa solicitud (véase la figura 13).

**Figura 13**

*Prueba de compareFaces en Postman*

![Prueba de compareFaces en Postman](img/5_Lambda_compareFaces_test.png)

## Backend y fotografía del perfil

El backend local (el código que atiende solicitudes y consulta datos) se encuentra en la carpeta `backend/`. Está desarrollado con Node.js, TypeScript y Express (herramientas para crear el programa); utiliza Sequelize (una herramienta para consultar datos) para acceder a MariaDB (la base de datos donde se guardan). El archivo `backend/src/app.ts` registra las rutas de usuarios (direcciones para solicitar información), y `backend/src/interfaces/routes/userRoutes.ts` contiene la ruta del perfil.

La aplicación consulta:

```text
GET https://202407391.aplicacionesweb2026.com/api/users/1/profile
```

La foto se obtiene del campo `body.fotoBase64` (la parte de la respuesta que contiene la fotografía como texto). El identificador de usuario `1` está fijo en el servicio de verificación facial; no se toma del formulario de inicio de sesión.

El backend dispone de rutas de autenticación (direcciones relacionadas con el acceso de usuarios), pero esta consulta de perfil y las llamadas a las Lambdas no agregan un token explícito (un comprobante de acceso) desde `VerificacionFacialService`. Es necesario revisar la configuración real del servidor y los permisos antes de exponerlos.

## Proyecto de código

### Ionic y Angular

La interfaz (lo que el usuario ve y utiliza) de la aplicación está en `src/`. En `src/app/pages/inicio/inicio.page.html` se encuentra el botón **Verificar con rostro**. Al presionarlo se llama al método `verificarRostro()` (la instrucción que inicia la verificación) de `inicio.page.ts`.

Este método llama a `VerificacionFacialService`, muestra que la verificación está en curso y presenta el mensaje final o el error. El servicio `src/app/services/verificacion-facial.service.ts` coordina las llamadas a las Lambdas, al plugin de Android y al backend del perfil.

En la práctica anterior se capturó la pantalla inicial con el botón de verificación facial (véase la figura 14):

**Figura 14**

*Pantalla inicial de la aplicación*

![Pantalla inicial de la aplicación](img/practica2_app_inicio.png)

El HTML contiene el botón y la página TypeScript llama al servicio de verificación (véase la figura 15):

**Figura 15**

*Código de la página de inicio en Ionic*

![Código de la página de inicio en Ionic](img/practica2_codigo_ionic.png)

### Capacitor

Capacitor conecta el código de Ionic con funciones nativas (propias del teléfono Android) mediante plugins (piezas que sirven de puente entre ambos lados) (Ionic, s. f.). En `capacitor.config.ts` la propiedad `webDir` (la ubicación de los archivos de la pantalla) indica que los archivos web generados están en `www/`.

En `src/app/services/face-liveness.ts` se declara la interfaz de la función `startLiveness` y se registra el plugin con el nombre `FaceLiveness`. Este nombre debe coincidir con el nombre declarado por el plugin nativo (véase la figura 16).

**Figura 16**

*Configuración de Capacitor*

![Configuración de Capacitor](img/practica2_capacitor_config.png)

La figura 17 presenta la siguiente captura.

**Figura 17**

*Puente FaceLiveness en TypeScript*

![Puente FaceLiveness en TypeScript](img/practica2_puente_typescript.png)

La preparación del proyecto Android se realiza con la compilación web (preparar los archivos de la pantalla para usarlos en la aplicación) y la sincronización de Capacitor (copiar esos archivos al proyecto Android):

```bash
npm install
npm run build
npx cap sync android
```

El primer comando instala las dependencias (herramientas que necesita el proyecto); el segundo genera la aplicación web en `www/`; el tercero copia la parte web y sincroniza los plugins con Android.

### Código nativo Android

1. `android/app/src/main/java/io/ionic/starter/MainActivity.java` registra `FaceLivenessPlugin` para que Capacitor pueda encontrarlo.
2. `FaceLivenessPlugin.kt` configura Amplify y recibe la llamada `startLiveness` desde TypeScript.
3. El plugin recibe el `sessionId` y la región, abre `LivenessActivity` y espera el resultado.
4. `LivenessActivity.kt` solicita permiso de cámara cuando es necesario. Dentro de `setContent` muestra el componente `FaceLivenessDetector` de Amplify.
5. Cuando la actividad termina, el plugin devuelve éxito o error a TypeScript.
6. `android/app/src/main/AndroidManifest.xml` declara la actividad de Face Liveness y los permisos de cámara e Internet.
7. `android/app/build.gradle` declara las dependencias de Amplify, Cognito y Compose.

El detector se muestra en Android mediante Kotlin (un lenguaje de programación para Android); no se dibuja como un componente HTML (una parte de una página web) de Ionic. JavaScript inicia la llamada a través del puente de Capacitor.

En `LivenessActivity.kt`, `FaceLivenessDetector` recibe la sesión y la región. Esta imagen muestra un fragmento generado a partir del archivo local (véase la figura 18):

**Figura 18**

*Detector Face Liveness en Android*

![Detector Face Liveness en Android](img/amplify_detector_android.png)

El plugin recibe la llamada desde TypeScript y abre la actividad (véase la figura 19):

**Figura 19**

*Plugin FaceLiveness de Android*

![Plugin FaceLiveness de Android](img/practica2_plugin_android.png)

La actividad principal registra el plugin (véase la figura 20):

**Figura 20**

*Registro del plugin en MainActivity*

![Registro del plugin en MainActivity](img/practica2_main_activity.png)

### Resultado en la aplicación

Después de cerrar el detector, el servicio consulta el resultado de la sesión, obtiene la foto del perfil y solicita la comparación. Si `isMatch` es verdadero (se encontró una coincidencia) muestra el porcentaje de similitud; si es falso (no se encontró) muestra que el rostro no coincide.

La aplicación debe probarse con acceso a Internet, permiso de cámara y una fotografía de perfil disponible. Los mensajes de error permiten identificar problemas durante el proceso.

En las siguientes capturas de la práctica anterior se muestra la prueba de vida. El detector pide al usuario acercarse y permanecer quieto (véase la figura 21):

**Figura 21**

*Prueba de vida: acercarse*

![Prueba de vida: acercarse](img/practica2_liveness_acercarse.png)

La figura 22 presenta la siguiente captura.

**Figura 22**

*Prueba de vida: permanecer quieto*

![Prueba de vida: permanecer quieto](img/practica2_liveness_quieto.png)

Al finalizar, la aplicación muestra el resultado de la comparación. En esta prueba se observó una coincidencia de 99.8 % (véase la figura 23):

**Figura 23**

*Resultado de verificación facial*

![Resultado de verificación facial](img/practica2_resultado.png)

## Repositorio y APK

El repositorio (el lugar donde se guarda y organiza el código del proyecto) está en GitHub (una página para almacenar y compartir repositorios):

https://github.com/JoseOrantes/dasarrollo_movil_proyecto

El repositorio contiene el código de Ionic, Android, las Lambdas y el backend.

El archivo de la aplicación Android es `joseorantes_v1.apk` (el archivo que se instala en un dispositivo Android).

## Glosario

- **API:** forma en que un programa pide información o servicios a otro programa y recibe una respuesta.
- **APK:** archivo que contiene una aplicación para instalarla en Android.
- **AWS:** conjunto de servicios de Amazon disponibles por Internet, como Lambda, Cognito y Rekognition.
- **Backend:** parte del sistema que recibe solicitudes, procesa información y consulta datos guardados.
- **Base de datos:** lugar organizado donde se guarda información, por ejemplo, los datos y la foto de un perfil.
- **Base64:** forma de convertir datos, como una imagen, en texto para poder enviarlos entre programas.
- **Capacitor:** herramienta que conecta una aplicación hecha con tecnología web con funciones propias de un teléfono.
- **Cognito:** servicio de AWS que permite administrar identidades y obtener credenciales temporales.
- **Credenciales:** datos o permisos que permiten acceder a un servicio. Las credenciales temporales vencen después de cierto tiempo.
- **CORS:** reglas que indican si una página web puede pedir información a otra dirección.
- **Desplegar:** publicar un programa o sus cambios en un servicio para que puedan utilizarse.
- **Face Liveness:** prueba que ayuda a comprobar que hay una persona real frente a la cámara.
- **Git:** herramienta que guarda el historial de cambios de los archivos de un proyecto.
- **GitHub:** plataforma en Internet donde se pueden guardar y compartir repositorios Git.
- **HTTP:** forma de comunicación que permite enviar solicitudes y recibir respuestas por Internet. HTTPS es su versión protegida mediante cifrado.
- **Identity Pool:** grupo de identidades de Cognito que permite obtener permisos temporales para acceder a AWS.
- **IAM:** servicio de AWS para administrar quién puede hacer qué dentro de una cuenta.
- **Interfaz:** pantallas, botones y demás elementos con los que interactúa el usuario.
- **JSON:** formato de texto que organiza información en campos para intercambiarla entre programas.
- **Lambda:** función o pequeño programa que AWS ejecuta sin que el desarrollador tenga que administrar un servidor dedicado.
- **Plugin:** pieza de código que añade una función o conecta dos partes de una aplicación.
- **Postman:** aplicación que permite enviar solicitudes a servicios y observar sus respuestas.
- **Región:** zona geográfica donde AWS ofrece sus servicios.
- **Rekognition:** servicio de AWS que analiza imágenes y videos.
- **Repositorio:** lugar donde se guardan y organizan los archivos de un proyecto y su historial de cambios.
- **Rol:** conjunto de permisos que indica qué acciones puede realizar una aplicación, función o usuario en AWS.
- **SDK:** conjunto de herramientas que ayuda a un programa a utilizar otro servicio, como AWS.
- **Servidor:** computadora o servicio que recibe solicitudes de otros programas y les responde.
- **Sesión:** intento individual de prueba de vida, identificado mediante un código.
- **Token:** comprobante digital que puede utilizarse para identificar a un usuario o autorizar una solicitud.
- **URL:** dirección web que indica dónde se encuentra un recurso o servicio en Internet.

## Referencias

Amazon Web Services. (s. f.-a). *Detecting face liveness*. https://docs.aws.amazon.com/rekognition/latest/dg/face-liveness.html

Amazon Web Services. (s. f.-b). *Identity pools console overview*. https://docs.aws.amazon.com/cognito/latest/developerguide/identity-pools.html

Amazon Web Services. (s. f.-c). *What is AWS Lambda?* https://docs.aws.amazon.com/lambda/latest/dg/welcome.html

Ionic. (s. f.). *Capacitor: Cross-platform native runtime for web apps*. https://capacitorjs.com/docs

