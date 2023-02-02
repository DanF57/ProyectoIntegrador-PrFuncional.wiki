## Carga de Csv
Esta primera parte de nuestro código nos permite cargar un archivo CSV llamado "movie_dataset.csv" ubicado en la ruta "C:\Users\Daniel\Downloads/movie_dataset.csv"
Utilizando la librería com.github.tototoshi.csv para leer el archivo y convertirlo en una lista de mapas, donde cada mapa representa una fila del archivo y las claves representan las columnas del archivo. Después de leer el archivo, se cierra el lector con el método close(). Asi permitiendo la lectura completa del csv hasta recorrer todos las filas y columnas del mismo. Este código es la primera parte de la extracción de datos de un archivo CSV.
```scala
import com.github.tototoshi.csv._
  val reader = CSVReader.open(new File("C:\\Users\\Daniel\\Downloads/movie_dataset.csv"))
  val data: List[Map[String, String]] = reader.allWithHeaders()
  reader.close()
```
## Lectura de Columnas
Ejemplo con columnas "title" y "director"
El código está leyendo las columnas "title" y "director" del archivo CSV. Para hacer esto, se utiliza la función "flatMap" para extraer los valores de la columna correspondiente y crear una lista para cada columna. Luego, imprime los valores de las listas "title" y "director". Esto muestra que el código está leyendo correctamente los valores de las dos columnas específicas.
```scala
  val title = data.flatMap(elem => elem.get("title"))
  val director = data.flatMap(elem => elem.get("director"))
  println(title) //List(Avatar, Pirates of the Caribbean: At World's End, Spectre, The Dark Knight Rises...)
  println(direcFrec) //List(James Cameron, Gore Verbinski, Sam Mendes, Christopher Nolan, Andrew Stanton, Sam Raimi, Byron Howard...)
```