### 1.- DIFERENCIA ENTRE IP PÚBLICA Y PRIVADA

La dirección de IP es un número que identifica a una dispositivo (generalmente una computadora) dentro de una red que utilice el protocolo IP, están formadas por 4 números separados cada uno por un punto que van desde 0.0.0.0 a 255.255.255.255. 
La Dirección IP es como el numero de identidad de una computadora, es por eso que mediante este se puede identificar a una computadora en Internet y por lo tanto saber su ubicación física.

IP públicas: Son visibles en todo Internet. Un ordenador con una IP pública es accesible (visible) desde cualquier otro ordenador conectado a Internet.

IP privadas (reservada): Es lo que usamos en nuestra red de área local (LAN), son las que típicamente vemos como 192.168.xxx.xxx (siendo la xxx.xxx un número que va desde 001 hasta el 254) 

Las IP públicas y privadas no son diferentes en sí mismas, como tampoco lo son las IP fijas y dinámicas. Tienen una forma y una función muy parecidas pero se utilizan en casos distintos.

**IP Pública**

Es la que tiene asignada cualquier equipo o dispositivo conectado de forma directa a Internet. Algunos ejemplos son: los servidores que alojan sitios web como Google, los router o modems que dan a acceso a Internet, otros elementos de hardware que forman parte de su infraestructura, etc.

Las IP públicas son siempre únicas. No se pueden repetir. Dos equipos con IP de ese tipo pueden conectarse directamente entre sí. Por ejemplo, tu router con un servidor web. O dos servidores web entre sí.

**IP Privada**

Se utiliza para identificar equipos o dispositivos dentro de una red doméstica o privada. En general, en redes que no sean la propia Internet y utilicen su mismo protocolo (el mismo "idioma" de comunicación).

Las IP privadas están en cierto modo aisladas de las públicas. Se reservan para ellas determinados rangos de direcciones. Son estos:

Para IPv4

De 10.0.0.0 a 10.255.255.255

172.16.0.0 a 172.31.255.255

192.168.0.0 a 192.168.255.255

169.254.0.0 a 169.254.255.255


![google](http://grabilla.com/0510c-df289dce-3e1f-430b-8c69-7f8af77550a2.png)

### 2.- ¿QUÉ ES FQDN?

Un FQDN (sigla en inglés de fully qualified domain name) es un nombre que incluye el nombre de la computadora y el nombre de dominio asociado a ese equipo. Por ejemplo, dada la computadora llamada «serv1» y el nombre de dominio «bar.com.», el FQDN será «serv1.bar.com.»; a su vez, un FQDN asociado a serv1 podría ser «post.serv1.bar.com.». En los sistemas de nombre de dominio de zonas, y más especialmente en los FQDN, los nombres de domino se especificarán con un punto al final del nombre.

La longitud máxima permitida para un FQDN es 255 caracteres (bytes), con una restricción adicional a 63 bytes por etiqueta dentro de un nombre de dominio. Las etiquetas FQDN se restringen a un juego de caracteres limitado: letras A-Z de ASCII, los dígitos, y el carácter «-» , y no distinguen mayúsculas de minúsculas. En 2004 se añadieron algunos caracteres como «ä, ö, ü, é, à, è...» como caracteres permitidos para las etiquetas.


### 3.- ENUMERAR SERVICIOS DE SERVIDORES

Existen gran cantidad de tipos de servidores o roles que estos pueden desempeñar. 
En la siguiente relación enumeramos algunos de los más comunes.

**Servidor de archivos:** 
es aquel que almacena y sirve ficheros a equipos de una red.

**Servidor de Directorio Activo/Dominio:** 
es el que mantiene la información sobre los usuarios, equipos y grupos de una red.

**Servidor de Impresión:** 
se encarga de servir impresoras a los equipos cliente y poner en la cola los trabajos de impresión que estos generan.

**Servidor de Correo:** 
se encarga de gestionar el flujo de correo electrónico de los usuarios, envía, recibe y almacena los correos de una organización.

**Servidor de Fax:**
gestiona el envío, recepción y almacenamiento de los faxes.

**Servidor Proxy:** 
su principal función es guardar en memoria caché las paginas web a las que acceden los usuarios de la red durante un cierto tiempo, de esta forma las siguientes veces que estos acceden al mismo contenido, la respuesta es más rápida.

**Servidor Web:** 
Almacena contenido web y lo pone al servicio de aquellos usuarios que lo solicitan.
Servidor de Base de Datos: es aquel que provee servicios de base de datos a otros programas o equipos cliente.

**Servidor DNS:** 
permite establecer la relación entre los nombres de dominio y las direcciones IP de los equipos de una red.

**Servidor DHCP:** 
este dispone de una rango de direcciones con el cual, asigna automáticamente los parámetros de configuración de red IP a las maquinas cliente cuando estas realizan una solicitud.

**Servidor FTP:** 
su función es permitir el intercambio de ficheros entre equipos, normalmente su aplicación va muy ligada a los servidores Web.



### 4.- ¿QUÉ ES UN SERVIDOR Y UN CLIENTE?

La arquitectura cliente-servidor es un modelo de aplicación distribuida en el que las tareas se reparten entre los proveedores de recursos o servicios, llamados servidores, y los demandantes, llamados clientes. Un cliente realiza peticiones a otro programa, el servidor, quien le da respuesta. Esta idea también se puede aplicar a programas que se ejecutan sobre una sola computadora, aunque es más ventajosa en un sistema operativo multiusuario distribuido a través de una red de computadoras.

Algunos ejemplos de aplicaciones que usen el modelo cliente-servidor son el Correo electrónico, un Servidor de impresión y la World Wide Web

![google](http://grabilla.com/0510c-8976d0b9-2142-4621-98cc-c782491433c2.png)