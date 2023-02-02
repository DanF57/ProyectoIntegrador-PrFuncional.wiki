## Modelado de la Base de Datos
- Modelo Conceptual
Dentro de este modelo vamos a definir todos los atributos que va a tener nuestra tabla general "movies", aquí aun no vamos a definir ningún tipo de llave, va a ser como una referencia que todo lo que tiene nuestro archivo de datos.
![](https://github.com/cdrodriguez7/ProyectoPics/blob/main/modelo%20conceptual%20(1).png)
<br> Para el siguiente paso identificamos la cardinalidad de cada atributo con nuestra tabla principal que va a ser “movies” y nos encontramos con los siguientes resultados: <br>
index		 → 	1:N<br> 
budget		 → 	1:N<br> 
homepage	 → 	1:N<br> 
id		 → 	1:N (llave principal)<br> 
keywords	 → 	1:N<br> 
original_language  → 	1:N<br> 
original_title	 → 	1:N<br> 
overview	 → 	1:N<br> 
popularity	 → 	1:N<br> 
release_date	 → 	1:N<br> 
revenue		 → 	1:N<br> 
runtime		 → 	1:N<br> 
status		 → 	1:N<br> 
tagline		 → 	1:N<br> 
title		 → 	1:N<br> 
vote_avarage	 → 	1:N<br> 
vote_count	 → 	1:N<br> 
director	 → 	1:N<br>
 
Tomando en cuenta que todas estas comparten la relación uno a muchos, van a tener una relación directa con la tabla principal y al no ser atributos compuestos ni multivaluados solo van a relacionarse como un atributo simple.
<br> Por otro lado, tenemos:<br> <br>
genres				 → 	N:M<br> 
production_companies		 → 	N:M<br> 
production countries		 → 	N:M<br> 
spoken_language		         →      N:M<br> 
cast				 → 	N:M<br> 
crew				 → 	N:M <br> 
<br>Al analizar la información dentro del .csv vimos que podemos encontrar información de valor dentro de los atributos "status" y "director" por lo que decidimos convertir estos atributos en entidades para poder manipular esta información por separado y sacarle provecho al momento de realizar explotaciones de datos.
<br>Con esta información pasamos a realizar la respectiva tabla de dependencias funcionales para poder avanzar en la construcción de nuestro modelado.
<br> ![](https://github.com/cdrodriguez7/ProyectoPics/blob/main/normalizacion%20(2).png)
<br> Ya indicadas las dependencias de cada columna podemos pasar al siguiente paso donde vemos el modelado lógico, identificando ahí las entidades y las llaves primarias y foráneas en caso de tenerlas, asi mismo, en los casos de las relaciones N:M indicamos la nueva entidad que nace al unir las llaves primarias de ambas entidades.
<br> ![](https://github.com/cdrodriguez7/ProyectoPics/blob/main/modelo%20logico%20(2).png) 
<br> Como ya mencionamos los procesos de limpieza y migración de los datos, solo nos falta explicar el proceso de inserción de estos datos en la base de datos pero podemos adelantarnos a como quedaría nuestro modelo físico una vez obtenido la base de datos materializada.
<br> ![](https://github.com/cdrodriguez7/ProyectoPics/blob/main/WhatsApp%20Image%202023-02-02%20at%2001.21.17.jpeg)

## Conexión a la Base de Datos
```scala
import scalikejdbc._
  Class.forName("com.mysql.cj.jdbc.Driver")
  ConnectionPool.singleton("jdbc:mysql://localhost:3306/nombre_de_schema", "user", "password")
  implicit val session: DBSession = AutoSession
```
## Creación de Sentencias INSERT INTO 
Las sentencias se crearán a través de la librería ScalikeJDBC. 
<br>Ejemplo con la columna tipo Json "production_companies"
```scala
  val companiesData = data
    .flatMap(row => row.get("production_companies"))   //Obtención de columna "production_companies" directamente del csv
    .map(Json.parse)                                   //Conversión de Strings obtenidos a Json con librería PlayJson
    .flatMap(x => x.as[List[JsValue]])                 //Mapeo de cada fila a variable de tipo List[JsValue]
    .map(x => (x("name").as[String], x("id").as[Int])) //Mapeo a Lista de Tuplas de tipo (String, Int)
    .toSet                                             //Conversión a Set para eliminar Tuplas repetidas

  val companies = companiesData.map(x =>               //Inserción de cada Tupla obtenida en el Set a la base de datos
    sql"""
    INSERT INTO production_companies(comp_id, comp_name)  
    VALUES
    (${x._2}, ${x._1})
    """.stripMargin  //Para eliminar caractéres que produce el IDE IntelliJ 
      .update
      .apply())

```
## Explotación de Datos
```scala
Val crewsG0: List[Map[String, Any]] =
    sql"""
      SELECT m.id, m.ori_title, c.crew_name, c.job
      FROM movies m
            JOIN movies_crew mc ON m.id = mc.id
            JOIN crew c ON c.credit_id = mc.credit_id
      WHERE c.department = 'Art' and c.gender = 0;
      """
      .map(_.toMap)
      .list.apply()
```