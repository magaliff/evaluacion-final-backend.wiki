### Evaluacion final Backend I

## Consigna

A partir de la siguiente arquitectura de microservicios, te pedimos implementar la misma utilizando Spring Cloud.
![image](https://user-images.githubusercontent.com/87030834/196459631-e0755b81-c33b-4656-bee0-ddef84ca33de.png)

 **movie-service**
 El microservicio gestiona las operaciones sobre las películas. Cada película tiene como
 atributo:
 *  id
 *  name
 *  genre
 * urlStream

**serie-service**
El microservicio gestiona las operaciones sobre las series. Cada serie tiene como atributos:
* id
* name
* genre
* seasons
   * id
   * seasonNumber
   * chapters
     * id
     * name
     * number
     * urlStream

**catalog-service**

El microservicio tiene como objetivo invocar a los microservicios Movies y Series. Estos
microservicios deben ser invocados cada vez que se carga una nueva película o serie y se
debe persistir la información que proporcionan ambos microservicios en una base de datos
no relacional de MongoDB con la siguiente estructura:

* genre
* movies
  * id
  * name
  * genre
  * urlStream

* series
  * id
  * name
  * genre
  * seasons
  * id
  * seasonNumber
  * chapters
    * id
    * name
    * number
    * urlStream

**Spring Cloud: traceo utilizando Zipkin**
Crear proyecto y configurar Zipkin server para recibir los mensajes de los
microservicios. Agregar Zipkin UI para visualizar las trazas.

* Configurar Zipkin en cada microservicio.

* Visualizar las comunicaciones entre los microservicios desde la interfaz que nos da
Zipkin UI.

* Deployment: todos los microservicios deberán deployarse en dockers.

**Resiliencia - Resilence4J**

Del proyecto anterior, se debe seleccionar uno de los servicios (preferentemente el que
consideres que será más utilizado) y adaptarlo para que el mismo sea tolerante a fallos.

Para lo anterior deberás:

* Definir esquema de resiliencia. Por ejemplo: doble redundancia, retry and
fallback, balanceo de carga, tiempos de warm up, reglas de circuito.

* Modificar el código de tu proyecto —aplicando alguna de las tres tecnologías
mencionadas— para que dentro del servicio seleccionado se aplique el
esquema definido.

_Como mínimo, el servicio deberá contar con:_
1. Doble redundancia.

2. Reglas del circuito (se puede crear un servicio que devuelva activo/inactivo en
función de la memoria disponible, uso del procesador, exceptions).

3. Descripción de la solución de redundancia, justificación (un comentario en el
código)

