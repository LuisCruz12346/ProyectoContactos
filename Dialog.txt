Dialogo



Automatizacion



Análisis de casos de prueba

Comenzamos analizando 4 portales web. Elegimos automatizar porque las pruebas manuales son repetitivas y lentas, y **automatizarlas nos da rapidez, repetibilidad y cobertura** (la mayor cantidad de casos y sus variantes): se ejecutan siempre igual, con más datos y sin depender de la persona que las corre.



Los portales fueron:



* **Consulta por lotes de CEP**: generar una **consulta de CEP**, consultar de 2 hasta 500 transferencias con un archivo TXT, un correo y un formato de descarga. Al hacerlo genera un token.
* **Consulta de resultado**: con el correo y el token se descarga un ZIP con los CEP y un TXT con la **información de cada consulta**.
* **Validación de CEP**: valida la **autenticidad** de un comprobante.
* **UbiCambio**: ubica en un mapa **bancos y casas de cambio** autorizadas para **comprar o vender dólares**.



Construcción de casos de prueba

Pasamos de pensar solo como **usuario a pensar como una persona que conoce el sistema y busca ponerlo a prueba.** Nos guiamos por cuatro preguntas:



* ¿Qué es visible y está disponible? Texto, entradas y enlaces.
* ¿Qué me permite hacer la página? Escribir texto, subir archivos y elegir opciones.
* ¿Qué hace el usuario normalmente? Consultar, obtener tokens y validar CEP.
* ¿Puedo alterar su comportamiento? Enviar datos inesperados (formatos inválidos, campos vacíos, archivos incorrectos).



Desarrollo y presentación



**Playwright** para construir los casos de prueba. Lo elegimos porque es **moderno y rápida comprension**, espera automáticamente a que los elementos estén listos (menos fallos), soporta varios navegadores.

**Java Swing** para una interfaz gráfica que permite **seleccionar y ejecutar cada caso fácilmente**, sin tocar código.



Casos concurrentes

**Simulamos varios clientes conectados al mismo tiempo**, como en un uso real, para observar cómo responde el portal bajo carga normal.



Con esto pasamos de probar a mano a tener un conjunto de pruebas repetible y accesible para cualquiera. 



CoDi

¿Qué necesidad resuelve?

Necesitábamos **simular el envio de avisos a los usuarios** como ocurre en una transferencia real, para poder **probar ese comportamiento sin depender del entorno productivo**.



Lo resolvemos con dos sistemas que trabajan en conjunto:



* Callback: **recibe una petición del sistema de CoDi** con un mensaje en un formato específico, hace **validaciones** internas y **devuelve un estado** al sistema que lo envió. Si el estado es válido, **solicita el envio del aviso**.
* Avisos: **recibe esa solicitud**, **valida** su estructura, **arma** el aviso con los datos correspondientes e **inserta** sellos de seguridad que garantizan integridad y no repudio. Después lo envía.

¿Cómo lo resuelve?



Construimos ambos **sistemas** de forma **independiente** con **Spring Boot**, **exponiendo sus endpoints por HTTPS** para que la comunicación sea segura.



Elegimos Spring Boot porque:



Permite crear servicios REST rápidamente, con poca configuración.

Facilita la validación de peticiones y la configuración de HTTPS.

Mantiene cada sistema independiente y fácil de desplegar.



Flujo:



* Callback valida la estructura sintáctica de la petición.
* Si es correcta, responde 0 (valido) y envia una petición a Avisos con un identificador único del mensaje.
* Avisos recibe el identificador y, con él, obtiene los datos para armar el cuerpo del aviso.



Así reproducimos el recorrido completo de un aviso, desde que se recibe la petición hasta que se genera, de forma controlada y segura





















CoDi

&#x20;- ¿Que necesidad resuelve?

&#x09;Se busca simular la generacion de avisos a los usuarios, busncando un comportamiento real de un usuario en una transferencia, por medio de dos sistemas principalmente:

&#x09;	- Callback: Sistema principalmente de recibir una peticion de sistema con un mensaje con un formato especifico. Se realizan validaciones internas, lo que genera un estado que regresa al sistema que le envio la peticion. Si se genera un estado valido se envia una peticion de envio a otro sistema enfocado para el envio de avisos

&#x09;	- Avisos: Recibe la peticion de envio. Valida la estructura de la peticion, y forma el aviso conforme a los datos de la peticion, insertando sellos de seguridad para dar integridad y no repudio y lo envio de nuevo.

* ¿ Como lo resuelve? 

  * Se construyo los dos sistemas de manera independiente por medio del Framework Spring Boot (¿Por que utilizarlo?) exponiendo los EndPoints con un canal de seguridad ya que se utiliza HTTPS.  

    * Callback: Valida la estructura sintactica de la peticion, si se valida responde con un 0 y se envia una peticion a Avisos con un identificador unico que reconoce el mensaje. 
    * Avisos: Recibe el mensaje captura dicho identificador y conforme a este obtiene los datos para el cuerpo del mensaje. 









Automatizacion





&#x09;- Analisis de casos de pruebas: Para un primer comienzo se analizaron 4 portales web, para la automatizacion (¿Por que automatizar?) de los casos de prueba.

&#x09;	- La consulta por lotes de CEP (Comprobante Electrónico de Pago), servicio de consulta Comprobante Electrónico de Pago de dos y hasta 500 transferencias por medio de un archivo TXT, un correo y el formato de descarga, generando un token. 

&#x09;	- Consulta el resultado, al proporcionar el correo asociado a la consulta y el token al generar la consulta obtendrá un archivo comprimido en formato ZIP con los CEP correspondientes y TXT sobre informacion de cada consulta.



&#x09;	- Validacion de CEPs: servicio enfocado en la validacion de los CEP’s. 

&#x09;	- UbiCambio: Enfocado para ubicar en un mapa bancos y casas de cambio autorizadas para comprar o vender dólares. 

&#x09;- Contruccion de los casos de prueba: En general, los casos de prueba se fueron planteando pasando de acciones de usuario a modificaciones realizadas por personas que tienen conocimiento:

&#x09;	-¿Que es visible y esta disponible? Texto, Entradas, Enlaces. 

&#x09;	-¿Que me permite la pagina? Introducir Textos, Insertar archivos, Elegir Opciones.

&#x09;	-¿Cuales son los casos esperados de usuarios? Realizar consultas, obtener tokens, validar Ceps. 

&#x09;	-¿Puedo modificar el comportamiento de la pagina? Realizar peticiones con informacion no esperada para la entrada. 

&#x09;- Desarrollo y presentacion: Para el desarrollo se utilizaron el Framework Playwridth (¿Por que Playwridght?)  para la construccion de los casos de prueba y java Swing para la construccion de una interfaz interactiva haciendo mas accesible la seleccion y corrimiento de cada caso de uso. 

&#x09;- Uso de casos concurrentes: Para observar el comportamiento de la pagina al tener varios clientes conectados simulando un uso normal. 

&#x09;



