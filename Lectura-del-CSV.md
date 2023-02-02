## Carga de Csv
```scala
import com.github.tototoshi.csv._
  val reader = CSVReader.open(new File("C:\\Users\\Daniel\\Downloads/movie_dataset.csv"))
  val data: List[Map[String, String]] = reader.allWithHeaders()
  reader.close()
```
## Lectura de Columnas
Ejemplo con columnas "title" y "director"
```scala
  val title = data.flatMap(elem => elem.get("title"))
  val director = data.flatMap(elem => elem.get("director"))
  println(title) //List(Avatar, Pirates of the Caribbean: At World's End, Spectre, The Dark Knight Rises...)
  println(direcFrec) //List(James Cameron, Gore Verbinski, Sam Mendes, Christopher Nolan, Andrew Stanton, Sam Raimi, Byron Howard...)
```