## Modelado de la Base de Datos
- Modelo Conceptual
Dentro de este modelo vamos a definir todos los atributos que va a tener nuestra tabla general "movies", aqui aun no vamos a definir ningun tipo de llave, va a ser como una referencia que todo lo que tiene nuestro archivo de datos.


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