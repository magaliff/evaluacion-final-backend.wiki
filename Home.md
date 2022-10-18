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
*      name
*      number
*      urlStream

**catalog-service**
El microservicio tiene como objetivo invocar a los microservicios Movies y Series. Estos
microservicios deben ser invocados cada vez que se carga una nueva película o serie y se
debe persistir la información que proporcionan ambos microservicios en una base de datos
no relacional de MongoDB con la siguiente estructura:

* genre
*   movies
*   id
*   name
*   genre
*   urlStream

*   series
*   id
*   name
*   genre
*   seasons
*    id
*    seasonNumber
*    chapters
*     id
*     name
*     number
*     urlStream

