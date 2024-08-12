## **En este apartado del wiki se mostrará todo lo investigado para la elaboración del proyecto con base en los issues de investigación dentro de este repositorio.**

### Definición y propósito de una clave de acceso:

Según amazon, a través de su página https://aws.amazon.com/es/what-is/api-key/ "Una clave de API es una cadena alfanumérica que los desarrolladores de API utilizan para controlar el acceso a sus API".


### Investigar formas de obtención y uso de claves de acceso:

Basado en lo aprendido en el proyecto pasado puedo decir que una API key se puede obtener solicitándola directamente con el dueño de la API o en caso de que utilices un API de pago, pues pagando por ella.
Igualmente, amazon nos dice que los casos de uso para una API pueden llegar a ser:
* Supervisión del uso de la API
* Solución de problemas de integraciones de API
* Identificación de proyectos



 ### Definición y propósito de los JWT Tokens.
López, L (2015), a través de su artículo que puedes encontrar en https://openwebinars.net/blog/que-es-json-web-token-y-como-funciona/ nos dice que un JWT (JSON Web Token) es un estándar qué está dentro del documento RFC 7519.

En el mismo se define un mecanismo para poder propagar entre dos partes, y de forma segura, la identidad de un determinado usuario, además con una serie de claims o privilegios.

Estos privilegios están codificados en objetos de tipo JSON, que se incrustan dentro de del payload o cuerpo de un mensaje que va firmado digitalmente.


 ### Investigar explicación de la codificación y decodificación de JWT Tokens.
López también nos dice que en la práctica, se trata de una cadena de texto que tiene tres partes codificadas en Base64, cada una de ellas separadas por un punto, como la que vemos en la imagen siguiente:
![image](https://github.com/user-attachments/assets/a65e1159-d9f8-467e-878a-3240c3ba8a12)

López también nos muestra las partes de un jwt token, decodificándolo en un debugger online, a continuación el ejemplo:
![image](https://github.com/user-attachments/assets/63c9698b-12dc-4a37-82a5-13ddb0f88744)

Luego, nos explica las tres partes de uno de estos tokens: 

**Header:** encabezado dónde se indica, al menos, el algoritmo y el tipo de token, que en el caso del ejemplo anterior era el algoritmo HS256 y un token JWT.

**Payload:** donde aparecen los datos de usuario y privilegios, así como toda la información que queramos añadir, todos los datos que creamos convenientes.

**Signature:** una firma que nos permite verificar si el token es válido.




 ### Herramientas para decodificarlos
A través de Javascript hay varias formas de decodificarlos utilizando diferentes bibliotecas, pero también se puede hacer sin el uso de estas:

1. Para empezar, primero debes crear una función para decodificarlo
2. Después, hay que utilizar la función atob para decodificar la parte del payload del token, que es la segunda parte de un JWT.
3. Esto se vería así: token.split('.')[1];
Como se mencionó antes, los JWT están formados por tres partes separadas por puntos (.): el header, el payload, y la firma. "split('.')" divide el token en un arreglo de tres partes. "[1]" selecciona la segunda parte del token, que es el payload, la parte que contiene la información útil que queremos decodificar.



## Investigación segunda parte

### 1. OAuth: Qué es, su propósito y cómo funciona
Qué es:
OAuth (Open Authorization) es un estándar abierto para la delegación de acceso. Es un protocolo que permite a las aplicaciones obtener acceso limitado a los recursos del usuario en un servidor, sin exponer las credenciales del usuario (como contraseñas). En lugar de proporcionar a la aplicación acceso completo a todos los datos, OAuth permite especificar un conjunto de permisos o datos a los que la aplicación puede acceder.

Propósito:
El propósito principal de OAuth es permitir que los usuarios compartan sus recursos protegidos con una aplicación de terceros sin revelar sus credenciales (nombre de usuario y contraseña). Por ejemplo, puedes usar OAuth para permitir que una aplicación acceda a tu cuenta de Google sin darles tu contraseña de Google.

Cómo funciona:
OAuth funciona a través de un flujo de autorización que involucra varios pasos:

Solicitud de autorización: La aplicación cliente solicita permisos para acceder a los recursos del usuario.
Consentimiento del usuario: El usuario da su consentimiento, normalmente a través de una página de autorización proporcionada por el servidor de recursos.
Token de autorización: Si el usuario consiente, el servidor de autorización devuelve un código de autorización a la aplicación cliente.
Intercambio del código por un token: La aplicación cliente envía el código al servidor de autorización, que devuelve un token de acceso.
Acceso a los recursos: La aplicación cliente utiliza el token de acceso para solicitar los recursos protegidos en el servidor de recursos.
Este flujo asegura que las credenciales del usuario nunca se compartan directamente con la aplicación cliente.

### 2. Google Cloud Console: Qué es, su propósito y cómo funciona
Qué es:
Google Cloud Console es una interfaz web que permite a los desarrolladores y administradores gestionar los recursos de Google Cloud Platform (GCP). A través de Google Cloud Console, se pueden crear, configurar y monitorear proyectos, servicios y recursos como máquinas virtuales, bases de datos, almacenamiento, y mucho más.

Propósito:
El propósito de Google Cloud Console es proporcionar una plataforma centralizada para gestionar todos los aspectos de los proyectos en GCP. Facilita la configuración, implementación y monitoreo de aplicaciones y servicios en la nube de Google.

Cómo funciona:
Google Cloud Console funciona como una interfaz gráfica que interactúa con los servicios de GCP a través de APIs. Los usuarios pueden realizar tareas como:

Crear y gestionar proyectos: Un proyecto en GCP agrupa recursos y servicios relacionados.
Configurar APIs y servicios: Activar y gestionar APIs específicas para utilizar servicios como Google Maps, Compute Engine, BigQuery, etc.
Gestionar permisos y seguridad: Controlar quién puede acceder a qué recursos en el proyecto.
Monitoreo y análisis: Verificar el rendimiento y el uso de los recursos, configurar alertas, y revisar registros de actividad.

### 3. Proceso para iniciar sesión y configurar un proyecto en Google Cloud Console
Iniciar sesión:

Accede a Google Cloud Console: Visita console.cloud.google.com e inicia sesión con tu cuenta de Google.
Aceptar términos: Si es la primera vez que utilizas Google Cloud, deberás aceptar los términos y condiciones.
Configuración de facturación: Debes configurar un método de pago, aunque Google ofrece un nivel gratuito para comenzar.
Configurar un proyecto:

Crear un nuevo proyecto:

En el menú superior, selecciona "Seleccionar un proyecto" y luego "Nuevo proyecto".
Asigna un nombre al proyecto y selecciona la organización o cuenta de facturación adecuada.
Haz clic en "Crear".
Activar APIs y servicios:

Dentro del proyecto, navega a "API y servicios" > "Biblioteca".
Busca la API que necesitas y haz clic en "Habilitar".
Configurar credenciales:

Si la API requiere autenticación, ve a "API y servicios" > "Credenciales".
Crea credenciales como una "Clave de API" o un "ID de cliente OAuth 2.0", dependiendo de tus necesidades.
Gestionar permisos:

Ve a "IAM & administración" para configurar quién puede acceder al proyecto y qué permisos tienen.

### 4. API de Geolocation: Qué es, su propósito y cómo funciona
Qué es:
La API de Geolocation es una interfaz que permite determinar la ubicación geográfica de un dispositivo. Esta API es comúnmente utilizada por aplicaciones web y móviles para proporcionar servicios basados en la ubicación.

Propósito:
El propósito de la API de Geolocation es obtener la ubicación del usuario o dispositivo para personalizar la experiencia del usuario, como mostrar direcciones, encontrar lugares cercanos, o brindar contenido relevante basado en la ubicación.

Cómo funciona:
La API de Geolocation puede obtener la ubicación del usuario utilizando diferentes fuentes, como:

GPS: Alta precisión, pero puede consumir más batería.
Redes Wi-Fi: Menos precisa que el GPS, pero más eficiente en cuanto a consumo de energía.
Redes móviles: Utiliza torres de telefonía celular para determinar la ubicación aproximada.
En la web, la API de Geolocation generalmente funciona de la siguiente manera:

Solicitud de acceso: El navegador solicita permiso al usuario para compartir su ubicación.
Obtención de la ubicación: Si el usuario concede el permiso, la API intenta obtener la ubicación del dispositivo utilizando las fuentes disponibles.
Respuesta: La API devuelve la ubicación (coordenadas de latitud y longitud) al solicitante.

### 5. Formspree.io: Qué es, su propósito y cómo funciona
Qué es:
Formspree.io es un servicio que permite a los desarrolladores de sitios web recibir correos electrónicos de formularios HTML sin necesidad de configurar un backend o servidor. Es una solución simple para manejar formularios de contacto en sitios estáticos o aplicaciones web sin servidor.

Propósito:
El propósito de Formspree es facilitar el manejo de formularios en sitios web, permitiendo a los desarrolladores recibir respuestas de formularios directamente en su correo electrónico, sin necesidad de implementar un sistema de backend complejo.

Cómo funciona:

Configuración del formulario HTML:
El desarrollador agrega un formulario HTML en su sitio web y configura la acción del formulario para que apunte a Formspree.

Envío de datos:
Cuando un usuario completa y envía el formulario, los datos se envían a Formspree.

Recepción de correos electrónicos:
Formspree procesa los datos y los envía al correo electrónico configurado.
Puedes recibir notificaciones por correo cada vez que alguien completa el formulario.
