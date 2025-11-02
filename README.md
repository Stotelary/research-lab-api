# <p style="text-align: center;"> **✨Desafío de investigación✨** </p>

<p style="text-align: right;">Ariel Damián Norambuena Burgos</p>
<p style="text-align: right;">Bootcamp Java, cohorte 22 - Javengers</p>

## HTTP 🆚 HTTPS
**HTTP** es una sigla que significa *Hypertext Transfer Protocol* (en español "Protocolo de Transferencia de Hipertexto"), y es un protocolo de nivel de aplicación (entiéndase: conjunto de reglas que utilizan las aplicaciones paraa comunicarse en una red, gestionando el formato de los datos, y las solicitudes y respuestas entre clientes y servidores), que permite que los navegadores (entendidos como clientes) **soliciten** recursos (como páginas HTML, imágenes y videos) a servidores web, y que el servidor **responda** entregando estos recursos.
En general funciona así:
1. El cliente, a través de un navegador, envía una **solicitud HTTP** (request) al servidor.
2. El servidor envía una **respuesta HTTP** (response) con los datos solicitados.
3. El cliente recibe acceso a los recursos que solicitó.


![Flujo de información HTTP](https://i.ibb.co/kVtZQr5D/emoji-michis.png)

**HTTPS** significa *Hypertext Transfer Protocol Secure* (Protocolo de Transferencia de Hipertexto Seguro) y es una extensión de **HTTP** que añade una capa de seguridad al cifrar la comunicación entre el cliente y el servidor, normalmente usando **TLS**. Esto resulta en que **HTTPS** sea más seguro porque evita que los datos sean interceptados o modificados por terceros.

### ¿Qué es TLS?
Sucesor de **SSL** (*Secure Sockets Layer*, o Capa de Enchufes Seguros), **TLS** (*Transport Layer Security*, o Seguridad de la Capa de Transporte) es un protocolo criptográfico que busca proteger la confidencialidad e integridad de los datos compartidos entre cliente y servidor (es decir, que ningún tercero pueda ver o modificarlos), y la autenticidad de los mismos. Esto último implica que al menos una de las partes (normalmente el servidor) pueda demostrar su identidad mediante un **certificado**.
#### ¿Cómo opera TLS?
El funcionamiento de TLS tiene dos pasos principales: el *handshake* y el *record*.

**Ⅰ. TLS *handshake* o "estrechado de manos"** es un proceso en el cual el cliente y el servidor negocian parámetros de seguridad, autentican al servidor (opcionalmente también al cliente), y acuerdan una clave de sesión que usarán para cifrar datos. Este intercambio ocurre cada vez que se inicia una comunicación que utilice HTTPS, incluyendo cuando un cliente ingresa a un sitio que utiliza HTTPS, llamadas a APIs y otros casos.

Todos los *handshake* utilizan criptografía asimétrica (que implica el uso de una clave pública y una privada, las cuales explicaremos en el paso a paso), pero los algoritmos de intercambio de claves pueden variar. Esto, junto al algoritmo de cifrado que se escoja, puede afectar los pasos que se siguen en el *handshake*. Para uso como ejemplo, el paso a paso de un *handshake* utilizando el algoritmo RSA de intercambio de claves, sería, a grandes rasgos: 

**1. El cliente envía un mensaje ClientHello**,  donde indica la versión de TLS que soporta, los *cipher suites* (algoritmos de cifrado) que soporta, y una cadena de bytes aleatorios, conocidos como el *"client random"* (aleatorio de cliente).

**2. El servidor responde con un ServerHello,** donde envía su **certificado SSL**, elige un algoritmo de cifrado entre los soportados por el cliente, y su propia cadena de bytes aleatorios, referida como *"server random"* (aleatorio de servidor)

**3. Autenticación:** El cliente verifica el **certificado SSL** con la autoridad que lo emite. Esto confirma que el servidor es quien dice ser, y que el cliente está interactuando con el dueño real del dominio.

**4. Secreto premaster:** El cliente envía otra cadena de bytes aleatoria, conocida como el **secreto premaster**. Esta cadena está encriptada con la **clave pública** (que el cliente obtiene del **certificado SSL** del servidor), y solo puede ser desencriptada por el servidor utilizando la **clave privada**.

**5. Se utiliza la clave privada:** El servidor desencripta el **secreto premaster**.

**6. Se crean las claves de sesión:** Tanto el cliente como el servidor generan **claves de sesión** en base al ***client random***, el ***server random*** y el **secreto premaster**. Cliente y servidor deberían llegar a los mismos resultados.

**7. Cliente listo:** El cliente envía un mensaje de "finalizado", que está encriptado con una **clave de sesión**.

**8. Servidor listo:** El servidor envía un mensaje de "finalizado", que está encriptado con una **clave de sesión**.

**9. Se ha alcanzado una encriptción simétrica segura:** El *handshake* está completo, y la comunicación continúa utilizando las **llaves de sesión**.

A partir de la versión 1.3 de TSL, el algoritmo de cifrado RSA ya no es utilizado, porque no se considera seguro. El *handshake* también se ha vuelto más corto. Hoy en día, se ve más bien así:

**1. *ClientHello:*** Cliente comunica la versión de TSL que soporta, el ***client random***, una lista de **algoritmos de cifrado** soportados (la lista es mucho más corta desde la versión 1.3, porque se han dejado de soportar algoritmos que se considerabn inseguros), e incluye los prámetros que se utilizarán para para calcular el **secreto premaster**, acortando la duración del *handshake*.

**2. El servidor crea un secreto master:** El  servidor ha recibido el ***client random*** y los parámetros que el cliente soporta. Ya tiene el ***server random*** porque lo puede generar por su cuenta, así que puede crear el **secreto master**.

**3. *ServerHello* y "finalizado"**: El ***ServerHello*** incluye el **certificado SSL** del servidor, una firma digital de todos los mensajes hasta este punto, el ***server random*** y el **algoritmo de cifrado** escogido. Dado que ya tiene el **secreto master**, también envía un mensaje de "finalizado".

**4. Pasos finales y "finalizado" del cliente**: Cliente autentifica el **certificado SSL** y la firma digital, general el **secreto master** y envía un mensaje de "finalizado".

**5. Se ha alcanzado una encriptción simétrica segura.**

![Paso a paso del handshake graficado por Cloudfare.com](https://cf-assets.www.cloudflare.com/slt3lc6tev37/5aYOr5erfyNBq20X5djTco/3c859532c91f25d961b2884bf521c1eb/tls-ssl-handshake.png)

**Ⅱ. TLS *Record protocol*** (protocolo de registro de TLC): una vez el el ***handshake*** establece un canal seguro, los datos de la aplicación (por ejemplo, **peticiones HTTP** y **respuestas de servidor**) pasan por el ***Record protocol***, que los empaqueta, cifra y envía. 

### ¿Por qué HTTPS es más seguro?
Como explicamos anteriormente, HTTPS es más seguro porque cifra la información entregada entre servidor y cliente, y autentifica a su emisor (servidor). Por lo anterior, es cada vez menos común encontrar sitios empleen HTTP, y en general los buscadores informan al usuario si está navegando en un sitio que utiliza HTTP (considerando no seguro) o HTTPS (considerado seguro).

![Sitio web no seguro en Chrome](https://i.ibb.co/9C0z9nR/Captura-de-pantalla-2025-11-01-130342.png)
![Sitio web seguro en Chrome](https://i.ibb.co/Cs7kFQtz/Captura-de-pantalla-2025-11-01-130107.png)

No usar HTTPS, entonces, vuelve mucho más fácil que terceras partes espíen la información entregada entre cliente y servidor, o la editen. También puede generar alertas de parte del buscador cuando un usuario intenta enviar solicitudes a esas páginas.

![Aviso de conexion no privada en Chrome](https://i.ibb.co/gZ6zkDX8/Captura-de-pantalla-2025-11-01-130248.png)

---
## Puertos de comunicación
En redes, un puerto de comunicación es un punto virtual en el que inician y terminan las conexiones en red. Están basados en software y los gestiona el sistema operativo del ordenador. 

La importancia de los puertos en para HTTP y para las conexiones de red en general radica en que aumentan la eficiencia de las conexiones. Esto se debe a que cada puerto acepta tipos de tráfico específicos, permitiendo que el ordenador determine rápidamente el tipo de información que está recibiendo en relación del puerto que está siendo utilizado para la conexión, y por ende sepa qué hacer con los datos. 

### Números de puerto
Cada puerto tiene un número asignado, lo que está estandarizado en todos los dispositivos conectados a redes (por ende, el puerto 80, por ejemplo, debería recibir el mismo tipo de tráfico dentro de mi celular, o de mi laptop)

Existen 65 535 números de puerto posibles, pero no todos se usan con regularidad. Algunos de los más utilizados son:

| Puerto(s) | Protocolo web asociado | Propósito |
| --- | --- | --- |
| 20 y 21 | FTP (*File Transfer Protocol*, o Protocolo de Transferencia de Achivos) | Transferir archivos entre cliente y servidor |
| 22 | SSH (*Secure Shell*, o Concha Segura) | Es uno de los muchos protocolos de Túnel, que crean conexiones seguras |
| 25 | SMTP (*Simple Mail Transfer Protocol*, o Protocolo Simple de Transferencia de Correo) | históricamente utilizado para el envío y recepción de correo electrónico |
| 53 | DNS (*Domain Name System*, o Sistema de Nombres de Dominio) | hace coincidir los nombres de dominio legibles por personas, con las direcciones IP legibles por la máquina, permitiéndonos acceder a sitios web y aplicaciones sin tener que memorizar sus IP |
| 80 | HTTP (*Hypertext Transfer Protocol*, o Protocolo de Transferencia de Hipertexto) | Predeterminado para las conexiones mediante HTTP |
| 123 | NTP (*Network Time Protocol*, o Protocolo de Tiempo de Red) | Permite que los relojes de ordenadores se sincronicen entre sí, lo que es fundamental para la encriptación.
| 179 | BGP (*Border Gateway Protocol*, o Protocolo de Puerta de Enlace de Frontera) | Establece rutas eficientes, por las que sistemas autónomos (grandes redes que forman internet) difunden las direcciones IP que controlan |
| 443 | HTTPS (*Hypertext Transfer Protocol Secure*, o Protocolo de Transferencia de Hipertexto Seguro) | Puerto predeterminado de HTTPS. Los servicios red que utilizan HTTPS para su encriptación también se conectan en este puerto |
| 587 | SMPT (*Simple Mail Transfer Protocol*, o Protocolo Simple de Transferencia de Correo)| Para envío y recepción de correo electrónico, más seguro y moderno que el puerto 25. Utiliza encriptación |
| 3306 | MySQL | Es el puerto estándar que utiliza la base de datos MySQL para aceptar conexiones de red, que permitan a las aplicaciones interactuar con los datos |
| 3389 | RDP (*Remote Desktop Protocol*, o Protocolo de Ordenador Remoto) | el RDP permite conectarse a un ordenador de escritorio de manera remota, utilizando otro dispositivo |
| 8080 | HTTP (*Hypertext Transfer Protocol*, o Protocolo de Transferencia de Hipertexto) | Comúnmente utilizado como alternativa para conexiones HTTP cuando el puerto 80 ya está siendo utilizado. Se utiliza a menudo para aplicaciones web, servidores proxy, y entornos de desarrollo y pruebas |

---
## Códigos de estado de respuesta HTTP

Al intentar acceder a un servidor utilizando el protocolo HTTP, recibimos un código numérico que indican el resultado de la solicitud y semántica de la respuesta, incluyendo indicación de si la solicitud fue exitosa o no. Estos códigos son los *status codes* o **códigos de estado de respuesta**  y, como indica el nombre, sirven para conocer el estado de la respuesta, si fue exitosa, y en caso de que no lo haya sido, por qué fracasó. 

Los códigos numéricos mencionados comienzan con un dígito del 1-5, el cual define la categoría de la respuesta, explicadas en la siguiente tabla:

| Categoría | Rango | Descripción general | Ejemplo de código |
| --- | --- | --- | --- |
| **1xx – Informativos** | 100–199 | El servidor recibió la solicitud y continúa el proceso. | 101 *Switching Protocols* (cambiando protocolos) |
| **2xx – Éxito** | 200–299 | La solicitud fue procesada correctamente. | 202 *Accepted* (aceptado) |
| **3xx – Redirección** | 300–399 | La solicitud fue redirigida a otro recurso. | 307 *Temporary Redirect* (redirección temporal) |
| **4xx – Error del Cliente** | 400–499 | Error causado por la solicitud del cliente. | 403 *Forbidden* (Prohibido) |
| **5xx – Error del Servidor** | 500–599 | El servidor tuvo un problema al procesar la solicitud. | 502 *Bad Gateway* (Mal Pórtico)|

Debemos conocer especialmente los siguientes tres códigos:
|Código numérico| Semántica | Descripción | importancia para diagnosticar errores en una API o en un proyecto web
| --- | --- | --- | --- |
| 200 | OK | La solicitud del cliente se ha procesado sin problemas | Sirve para generar excepciones si sucede un error. Por ejemplo, podemos programar la API para que realice una acción si la solicitud previa se procesó sin problemas (ejemplo: "if respuesta.status_code == 200"), pero entregue un mensaje de error en caso contrario.|
| 404 | *Not Found* (no encontrado) | Significa que el servidor no pudo encontrar el recurso solicitado por el cliente. Este código no indica si el recurso está ausente de manera temporal o permanente. En el caso de remoción permanente, se debería utilizar el error 410 - *Removed*. | Este error implica que estamos buscando un recurso en un lugar en el que no se encuentra. Esto puede implicar que el recurso que buscamos ha sido movido o eliminado, pero si sabemos que el recurso existe, este error nos indicaría que hemos cometido un error al solicitarlo (por ejemplo, usamos un enlace errado)|
| 500 | *Internal Server Error* (Error interno del servidor) | Indica que el servidor encontró una condición inesperada que le impidió completar la solicitud. Este código de error es una respuesta genérica, que en general ocurre cuando el servidor no puede encontrar un código 5xx específico que se adapte a la situación encontrada | Implica que el problema se encuentra en el servidor, y no responde a la solicitud que realizamos. |

---
## Métodos HTTP

* **GET**: Su tipo de operación es consultar. Solicita datos de un recurso en específico, y los consulta, pero no puede modificarlos.
    
    Ejemplo en Pseudocódigo:

        INICIO
        1. DEFINIR url = "https://randomuser.me/api/?results=1"
        2. Crear la solicitud con el método GET
        3. Convertir a JSON(datos)
        5. Enviar la solicitud al servidor.
        6. Procesar la respuesta del servidor.
        7. si el código de estado de la respuesta es 200 (OK), entonces imprimir  "Género: " + user ["gender"]
        Imprimir "Nombre:" + user["name"]["first"]
        imprimir "País:" + user["location"]["country"]) 
        8. Sino, imprimir "Error al buscar usuario. Código: {código de estado de la respuesta}"
        FIN
            

* **POST**: Su tipo de operación es crear o actualizar. Envía datos a un servidor para crear o actualizar un recurso.

    Ejemplo en pseudocódigo
    
        INICIO
        1. DEFINIR url = "https://jsonplaceholder.typicode.com/posts/1"
        2. DEFINIR datos = {
            "userID" = "538"
            "id" = "1"
            "title" = "¿Cómo saber que la tierra no es plana?"
            "body" = "los gatos ya habrían tirado todo por el borde"
            }
        3. Crear la solicitud crear_post con el método POST
        4. Convertir a JSON(datos)
        5. Enviar la solicitud al servidor.
        6. Procesar la respuesta del servidor.
        7. si el código de estado de la respuesta es 201 (created), entonces imprimir "Post creado con éxito"
        9. Sino, imprimir "Error al actualizar el post. Código: {código de estado de la respuesta}"
        FIN


* **PUT** Su tipo de operación es crear o actualizar. Envía datos a un servidor para crear o actualizar un recurso. Se diferencia de **POST** porque las solicitudes **PUT** son idempotentes, es decir, repetir la misma solicitud varias veces no cambia el resultado. En contraste, repetir varias veces una solicitud **PUT** resultará en crear el mismo recurso varias veces.

 
    Ejemplo en pseudocógico:
    
        INICIO
        1. DEFINIR url = "https://jsonplaceholder.typicode.com/posts/1"
        2. DEFINIR nuevos_datos = {
            "userID" = "538"
            "id" = "1"
            "title" = "Vi a mi perro seguirse la cola"
            "body" = "y pensé que los perros son fáciles de entretener. Luego noté que me estaba entreteniendo viendo al perro seguirse la cola"
            }
        3. Crear la solicitud de actualizar_post, con el método PUT
        4. Convertir a JSON(datos)
        5. Enviar la solicitud al servidor.
        6. Procesar la respuesta del servidor.
        7. si el código de estado de la respuesta es 200 (OK) o 204 (No content), entonces imprimir "Post actualizado con éxito".
        8. Sino, si el código de estado de la respuesta es 201 (created), entonces imprimir "Post creado con éxito"
        9. Sino, imprimir "Error al actualizar el post. Código: {código de estado de la respuesta}"
        FIN

* **DELETE:** Su tipo de operación es eliminar. Elimina el recurso especificado
    
    Ejemplo en pseudocógico:
    
        INICIO
        1. DEFINIR url = "https://jsonplaceholder.typicode.com/posts/1"
        2. Crear la solicitud DELETE
        3. (Opcional) añadir headers si se requiere autenticación
        4. Enviar la solicitud al servidor.
        5. Procesar la respuesta del servidor.
        6. si el código de estado de la respuesta es 200 (OK) o 204 (No content), entonces imprimir "Post eliminado con éxito".
        7. Sino, imprimir "Error al eliminar el post. Código: {código de estado de la respuesta}"
        FIN

* **HEAD:** Su tipo de operación es consultar. Similar a **GET**, pero no cuenta con un cuerpo de respuesta, solo headers. Útil para revisar la existencia de recursos y tener una noción de qué entregaría una solicitud **GET** sin, de hecho, hacerla. 
* **PATCH:** Su tipo de operación es actualizar. Aplica modificaciones parciales a un recurso.
* **OPTIONS:** Su tipo de operación es consultar. Describe las opciones de comunicación para el recurso objetivo.

---
## Reflexión personal

Dentro de este trabajo de investigación aprendí datos valiosos respecto a cómo se llevaa a cabo la comunicación entre servidores y clientes. Creo que los datos más relevantes levantados son los relacionados a seguridad en la web y protocolos que son necesarios de utilizar para evitar ataques y apropiación indebida de la información compartida entre cliente y servidor. Su importancia, en mi opinión, radica en que manejar esta información es útil para auto-defensa como usuario, y para protección de la seguridad de los usuarios como futuro desarrollador.

En general aplicaría toda esta información en la creación de mis propias APIs como guía respecto a maneras eficientes y seguras de llevar a cabo tales proyectos, al igual que nociones generales respecto de cómo funcionan, por qué se generan errores, y por dónde comenzar a resolverlos.