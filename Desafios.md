## Desafíos y soluciones durante el desarrollo del laboratorio  

Durante el desarrollo del laboratorio surgieron varios desafíos, los cuales tuvimos que solucionar para completar la simulación con éxito:  

### 1. Simulación de Internet con conocimientos básicos  
Uno de los primeros retos fue encontrar una forma de simular Internet utilizando nuestros conocimientos básicos. Para esto, empleamos una **nube en Cisco Packet Tracer**, que nos permitió representar la conexión a Internet sin necesidad de agregar múltiples dispositivos ni realizar configuraciones extensas.  

### 2. Problemas con el router WRT300N  
Inicialmente, planeábamos utilizar el **router WRT300N**, pero no logramos que funcionara correctamente con la conexión a la nube. Para resolver este problema, decidimos **separar sus funciones** en distintos dispositivos específicos:  
- **Un router** para la gestión de direcciones IP y ruteo.  
- **Un switch** para la conexión de dispositivos cableados.  
- **Un access point** para la conexión de dispositivos inalámbricos.  
Esta división nos permitió replicar la funcionalidad del **WRT300N** de manera efectiva.  

### 3. Mensajes que no salían de la red de origen  
Tras realizar las conexiones, notamos que los mensajes no podían salir de la red de origen. Investigamos el problema y encontramos que la solución era implementar **ruteo estático** en los routers. Al tratarse de solo dos redes, el **ruteo estático** fue una solución sencilla y efectiva para establecer la comunicación entre ellas.  

Gracias a la resolución de estos desafíos, logramos completar la simulación con éxito y asegurar la conectividad entre ambas redes.  
