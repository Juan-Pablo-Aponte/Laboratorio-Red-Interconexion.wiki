## Elementos para cada red 
### Red Lan Hogar:  
**nodos finales:** computador personal, computador portátil, teléfono inteligente 0, teléfono inteligente 1 y teléfono inteligente 2.<br>\
![image](https://github.com/user-attachments/assets/d6ab9fb8-3956-4125-a327-28311fe8221d)
**<br>Acces Point:** El acces point-pt permite que los dispositivos se conecten de forma inalámbrica a la red Lan cableada.<br>
![image](https://github.com/user-attachments/assets/c5b5826a-36c0-42b3-b6a1-2a6be7f6c297)
<br>
**<br>Switch:** Switch ethernet 2960 que es un dispositivo conmutador independiente de configuración fija del cual se usa su conectividad Fast Ethernet.<br>
![image](https://github.com/user-attachments/assets/8e082814-6df2-488a-8474-c60795d2f30c)<br>
**<br>Router:** Se usa el router 1941 para para conectar la red Lan al internet <br>
![image](https://github.com/user-attachments/assets/7ad5ecb7-abd6-494d-89f2-16741ecb8b8b)<br>
**<br>modem:** Se usa el modem DLS modem para convertir la señal del router a señales analógicas y así poder usar la estructura de telecomunicaciones y acceder a ka red Wan.<br>
![image](https://github.com/user-attachments/assets/f391fbb9-083f-4336-a4c3-63ef7d99b2b6)
<br>
### Red Lan Oficina Netflix: 
**nodos periféricos:** servidor web, servidor DNS y servidor DCHP<br>
![image](https://github.com/user-attachments/assets/174cb726-ab4c-4872-954b-a4a70ec9af98)<br>
**nodo central:** Switch ethernet 2960 que es un dispositivo conmutador independiente de configuración fija del cual se usa su conectividad Fast Ethernet.<br>
![image](https://github.com/user-attachments/assets/8e082814-6df2-488a-8474-c60795d2f30c)<br>
**Gateway:** Se usa el router 1941 <br>
![image](https://github.com/user-attachments/assets/7ad5ecb7-abd6-494d-89f2-16741ecb8b8b)<br>
## Tipos de red y topología de cada una
### Red Lan Hogar:
<br>Se encuentra en la casa de Anita y sus familiares,esta red la componen los nodos finales y router, dispositivos que se encuentran en esa casa, para la solución de este laboratorio se determino que la conexión entre estos dispositivos iba a ser para el computador personal con cable ethernet y para el laptop y celulares inalámbrica, se usaron varios celulares suponiendo que cada miembro de la familia de Anita tuviera uno.
Se escogió conexión inalámbrica para los células y el laptop ya que son dispositivos diseñados para ser portátiles y la conexión inalámbrica permite la libertad de movimiento.
El computador personal se conecto con cable ethernet ya que su libertad de movimiento no es una ventaja para este tipo de computadores como si lo pueden ser una velocidad de conexión mas estable y rápida porque el cable evita interferencias externas como paredes u otros dispositivos.<br>

**Topología Red Lan Hogar:** Se escogió una topología de estrella como mas adecuada ya que cada nodo final esta conectado al dispositivo centralizado que seria el router encargado de distribuir los datos a donde sea necesario ya sea de forma inalámbrica o por cable, finalmente este router es el puente para acceder a internet.
![image](https://github.com/user-attachments/assets/a3644d23-2f37-4208-930c-08db16b4cb31)

### Red Lan Oficina Netflix:  
<br> Para Implementar el servicio de netflix se estableció una oficina que funciona a distancia de la casa de Anita la cual contiene tres servidores
donde el servidor web contiene la pagina web de netflix y todos su servicios, el servidor DNS permite que el cliente pueda acceder a netflix por su nombre sin saber su dirección ip  y el servidor DHCP asigna una dirección ip dinámicamente a cada nodo final de la casa de Anita que quiera acceder a la red. Adicionalmente se usa un switch en esta red para que maneje los dominios de colisión que pueden generar los servidores y genera un único dominio de colisión que se le envía al router para que los servidores puedan acceder a internet.
<br>**Topología Red Lan Oficina Netflix:** Se escogió una topología de estrella como mas adecuada donde cada servidor es un nodo periférico y se conecta al switch el cual es el nodo central en nuestra red el cual se implemento para reducir colisiones por lo que es un intermediario útil entre los servidores y el Gateway.<br>
![image](https://github.com/user-attachments/assets/7b94dc49-6dab-43e1-923b-a00cb24e8047)
<br>
### Red Wan:  
<br> Esta red es la que que conecta las dos redes Lan ya que involucra dispositivos en grandes áreas geográficas que es un caso que se puede dar donde la casa de Anita queda lejos de la oficina de netflix que le provee el servicio web.<br>
**Topología Red Wan:**<br>

![image](https://github.com/user-attachments/assets/3d231ab4-4206-4a92-883a-72438b7dc58e)

## Arquitecturas y Servicios
![image](https://github.com/user-attachments/assets/ee61fd19-3c43-4529-a761-fcad78c3857b)


### DNS (Sistema de nombres de dominio) 
<br>Para poder administrar la resolución de los nombres de dominio se estableció el servidor DNS en la red LAN con cada dispositivo que esta conectado, ya que esta se tiene entendido con los nombres de dominio como netflix.com en las direcciones IP, esto permite a la familia de Anita y a ella acceder sin necesidad de validaciones y direcciones numericas, asimismo tener mayor facilidad para acceder a los servidores de netflix. Sin este servidor, seria complejo para la familia entrar ya que tendrian que acceder con configuraciones manuales con las direcciones IP.<br>
### DHCP (Protocolo de configuración dinámica de host).
 <br>Se implementó un servidor DHCP la cual automatiza la gestion de direcciones IP que estan dentro de la red, facilitando a la familia de Anita al asignar automaticamente la direccion IP y tengan una configuracion de red adecuada de forma dinámica, garantizando que cualquier dispositivo posean y que tengan netlfix este en una red adecuada, también proporciona la puerta de enlace y el servido de DNS, y esto garantiza que la familia de Anita carezca de inconvenientes de conectividad a los servicios de web necesitados para entrar a netflix.<br>

## Protocolos y Modelos de Comunicación 
### Protocolo TCP
<br>Este modelo TCP en la capa de transporte, se encarga en generar una comunicación eficaz por un establecimiento, verificación de datos y retransmisión<br>
### Protocolo IP
<br>Este modelo IP en la capa de red, se encarga de orientar y enviar el envío de paquetes a su destino conveniente.<br>
### Protocolo HTTP
<br>Este modelo HTTP o navegación web, se encarga de permitir el acceso al contenido de la aplicación online, desde la dirección de netflix.com, ademas conectando los otros protocolos generando una forma eficiente y estable para la familia el conectarse, navegar, y ver el contenido de netflix de manera fluida.<br>

**capa de aplicación:**/ Esta capa consiste en la interacción que se hace usuario y aplicación, donde esta la comunicación directamente con los servicios de la red, en este capa se toman en cuenta los protocolos HTTP, DNS, DHCP, que crea un proceso optimo para el usuario la comunicación con los servicios de la red.

**capa de transporte:**/ Esta capa establece la seguridad de el usuario al comunicarse con los servidores de internet, donde es esencial el protocolo de TC, donde suministra una navegación segura y sin errores para poder navegar de forma fluida.

**capa de red:**/ Esta capa utiliza el protocolo IP para autorizar y asignar direcciones para cada dispositivo que se conecte y se envié de la mejor forma la información, además se comunica con servidores como el DNS.

**capa de interfaz de red:**/ Esta capa es la que establece la comunicación entre los dispositivos utilizados en la red local y también en las direcciones físicas, en este caso el router, switch y los dispositivos incluidos tienen direcciones MAC, donde asocia los equipos en la red local. En esta capa también son esenciales el ethernet y wifi, ya que son los que transmiten la información de manera inalámbrica o conectada directamente.

**capa física:**/ Esta capa establece los medios de comunicación de los datos, en este caso se usa el ethernet con la pc que se utiliza que se conecta directamente al router, y wifi que es la forma inalámbrica y que puede ser optima por la cantidad de dispositivos que se conectan.

