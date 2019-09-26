TTN MAD V2 es un nodo LoRaWAN desarrollado por la comunidad The Things Network Madrid con los siguientes requerimientos:

* Flexibilidad. Permite abordar muchos casos de uso gracias a sus diversas configuraciones.
* Tamaño reducido y bajo consumo.
* Montaje DIY.
* Bajo coste.

![photo_2019-09-26_18-22-55](https://user-images.githubusercontent.com/52624907/65706761-72a4f500-e08b-11e9-8a55-eb06da49d2a5.jpg)

TTN MAD V2.2 es un nodo IoT (Internet of Things), es decir, un dispositivo capaz de enviar las mediciones de sus sensores (puerta abierta, temperatura, presión, humedad, acelerómetro…) a Internet, y de recibir instrucciones de Internet para controlar sus actuadores (LED, buzzer…).

TTN MAD V2.2 utiliza la tecnología de radio LoRa, cuyas principales características son:

* Funciona en la frecuencia de 868 MHz. Esta frecuencia se encuentra dentro de las denominadas bandas ISM (industrial, científica y médica), que son bandas libres, es decir, bandas que cualquiera puede usar libremente (sin abonar tasas) cumpliendo las restricciones que impone la norma (básicamente transmitir por debajo de 25 mW y cumplir un ciclo de trabajo máximo del 1%).
* Tiene un largo alcance: desde cientos de metros en zonas muy densamente urbanas, hasta kilómetros en zonas rurales. Su nivel de penetración es alto, y es muy resistente a interferencias.
* Consume muy poca energía; un nodo como el TTN MAD V2.2 puede durar años con un mismo juego de baterías.
* Es muy lenta; la velocidad de transmisión máxima es 50 Kbps. Esto, unido a las restricciones de ciclo de trabajo, impide utilizar LoRa para enviar flujos de audio o vídeo. La carga de pago máxima de un paquete LoRa son 222 bytes. Por este motivo LoRa se utiliza principalmente en aplicaciones de telemetría y actuación básicas.
TTN MAD V2.2 es un producto ampliable; en su configuración básica funciona como un simple sensor de puerta abierta, pero pueden añadírsele más componentes a posteriori para ampliar sus posibilidades (sensores de temperatura, presión, humedad, acelerómetro, GPS…)

TTN MAD V2.2 ha sido diseñado para que cualquier usuario pueda montarlo por sí mismo, al menos en su configuración básica. 
En la siguiente tabla se resumen las distintas configuraciones de este nodo y sus requerimientos:


|Configuración|Descripción|Requerimientos y observaciones
|---|---|---
Configuración básica|El nodo carece de sensores, pero puede utilizarse para enviar paquetes o mapear coberturas con ttnmapper.|Básicamente consiste en un Arduino Pro Mini más un modem de radio RFM95W.
Extensión Hall|Consiste en un sensor de efecto hall que sirve para detectar la apertura de puertas o ventanas.|
Extensión auxiliar I2C|Permite utilizar sensores basados en la tecnología I2C, como el BME280.|
Extensión auxiliar booster|Permite regular la tensión de funcionamiento a 3.3V desde cualquier fuente de al menos 1.2V (por ejemplo, una sola batería AA).|
Extensión auxiliar puerto de ampliación|Consiste en un conector FPC que expone varios de los pines del nodo para que puedan añadirse otros sensores/actuadores (GPS, HDC2080…)|Por ejemplo, puede utilizarse para introducir un sensor de temperatura dentro de un congelador dejando el resto del nodo en el exterior (evitando así la degradación del rendimiento de las baterías).
Extensión WiFi|Permite configurar el nodo a través de una página web y, potencialmente, podría utilizarse en tareas de geolocalización basadas en la ubicación de los puntos de acceso WiFi.|Requiere la extensión auxiliar booster.
Extensión LDR|Consiste en un sensor de luminosidad básico.|Requiere la extensión auxiliar booster.
Extensión NTC|Consiste en un sensor de temperatura básico.|Requiere la extensión auxiliar booster.
Extensión LED|Consiste en un LED que podemos controlar desde Internet.|
Extensión Buzzer |Consiste en un buzzer de frecuencia fija que podemos controlar desde Internet.|	
Extensión memoria ferromagnética|Permite almacenar datos de forma permanente, aunque el nodo pierda la alimentación eléctrica.|Requiere las extensiones auxilaires booster e I2C. Si vamos a registrar nuestro nodo en la red mediante ABP, es muy recomendable realizar esta extensión para almacenar los contadores de paquetes.
Extensión BME280|Consiste en un sensor de temperatura, presión y humedad.|Requiere la extensión auxiliar I2C.
Extensión BMA253/BMA400|Consiste en un acelerómetro de 3 ejes, con el que podemos detectar la orientación del nodo, impactos, contar pasos…|Requiere la extensión auxiliar I2C.
Extensión PIR|El PIR es un sensor de presencia.|Requiere la extensión auxiliar booster.
Extensión GPS|Permite añadir un GPS + Mangnetómetro|Requiere las extensiones auxiliares booster, I2C y puerto de ampliación.

TTN MAD V2.2 está basado en un Arduino Pro Mini para que resulte fácil de programar y familiar a cualquiera con cierta experiencia en el contexto maker. Pero esto también impone una limitación: la memoria de programa disponible en el Arduino Pro Mini es de sólo 32 KBytes. Por este motivo, puede resultar muy complicado hacer funcionar a la vez algunas de las extensiones que requieren más código; como el GPS, acelerómetro o BME280. Se recomienda, al menos inicialmente, no integrar más de una de estas extensiones en el mismo nodo.
La configuración básica puede montarse utilizando un sencillo soldador de lápiz, pues la mayoría de los componentes son de orificio pasante o con pads castelados.
Sin embargo, las extensiones auxiliares utilizan componentes de montaje superficial para los que se recomienda disponer de un soldador de aire caliente o un horno de reflow.

