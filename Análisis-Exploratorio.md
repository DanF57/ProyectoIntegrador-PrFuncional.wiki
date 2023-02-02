## Columnas Tipo Texto
```scala
  val homepage = data.flatMap(elem => elem.get("homepage"))
  val keywords = data.flatMap(elem => elem.get("keywords"))
  val overview = data.flatMap(elem => elem.get("overview"))
  val tagline = data.flatMap(elem => elem.get("tagline"))

  val genres = data.flatMap(elem => elem.get("genres"))
  val original_language = data.flatMap(elem => elem.get("original_language"))
  val status = data.flatMap(elem => elem.get("status"))
  val title = data.flatMap(elem => elem.get("title"))
  val director = data.flatMap(elem => elem.get("director"))
```
- Función para Obtener Frecuencias
<br> Como el nombre mismo lo dice, vamos a sacar la cantidad de veces que se repiten los valores de cada columna para que a la final, al ordenarlos de mayor a menor, tomemos los 5 valores mas altos 
```scala
  def frecuencia(columna: List[String]) : List[(String, Int)] = {
    columna
      .groupBy(x => x)
      .map(t => (t._1, t._2.length))
      .toList
      .filter(_._1.nonEmpty)
      .sortBy(_._2)
      .reverse
      .take(5) //Hacer Consulta más Corta (Top 5)
  }
```
- Obtención de Gráficas
<br> Cabe recalcar que las columnas homepage , overview, tagline y keywords no fueron tomadas en cuenta para obtención de frecuencia ni obtención de gráficas, esto debido a que cada película tiene un valor único para estos. 
<br> Para proceder con la graficación de las tablas aplicamos las funciones de la libreria "evilplot" en donde nos va a permitir en este caso hacemos presente nuestro "Top 5 Directores" que al trabajar con el valor obtenido dentro de la frecuencia nos ilustra a los directores que han participado en mas películas 
```scala
   val direcFrec = frecuencia(director)
   val barDirec = barValues(direcFrec)
   BarChart
      .custom(barDirec.map(Bar.apply),
        spacing = Some(50),
        barRenderer = Some(labeledByColor))
      .title("Top 5 Directores de Películas")
      .standard(xLabels = direcFrec.map(_._1))
      .render()
      .write(
        new File("PATH/Top5Directores.png"))
```
![](https://github.com/DanF57/ProyectoIntegrador-PrFuncional/blob/main/Gr%C3%A1ficas/Top5Directores.jpg)
## Columnas Numéricas
```scala
  val presupuestos = numericColumn("budget")
  val popularity = numericColumn("popularity")
  val revenue = numericColumn("revenue")
  val runtime = numericColumn("runtime")
  val vote_average = numericColumn("vote_average")
  val vote_count = numericColumn("vote_count")
```
- Función para Obtener Estadísticas Básicas
<br> En el caso de valores numéricos vamos a ir obteniendo tanto el valor máximo, valor mínimo y promedio (estos dos últimos sin tomar en cuenta los ceros encontrados con el fin de obtener un resultado significativo. Tanto el valor máximo como mínimo se pueden encontrar aplicando las funciones .max y .min respectivamente a excepción del promedio ya que aquí definimos una función como se muestra en el siguiente grafico.
```scala
  def estadisticasBasicas(columna: List[Double]) : Seq[Double] ={
    def average(valores: List[Double]): Double = {
      val t = valores.foldLeft((0.0, 0))((acc, currVal) => (acc._1 + currVal, acc._2 + 1))
      t._1 / t._2
    }
    //Max
    val maximo = columna.max
    //Min sin 0s
    val minimo = columna.filter(_ > 0).filter(_ > 1).min
    //Promedio sin 0s
    val promedio = average(columna.filter(_ > 0))

    Seq[Double](minimo, maximo, promedio)
  }
```
- Obtención de Gráficas
<br> Asi como para las graficas de los valores de tipo texto vamos a aplicar la misma librería del "evilplot" y vamos a ir obteniendo los tres parámetros mencionados de cada columna como en este caso presentamos la grafica de presupuestos.
```scala
val presupuestoMmP = estadisticasBasicas(presupuestos)
val labelsvA = Seq("Minimo", "Maximo", "Promedio")

  BarChart
    .custom(presupuestoMmP.map(Bar.apply), spacing = Some(20), barRenderer = Some(labeledByColor))
    .title("Presupuestos MmP")
    .standard(xLabels = labelsvA)
    .render()
    .write(new File
    ("PATH/Presupuestos.png"))
```
![](https://github.com/DanF57/ProyectoIntegrador-PrFuncional/blob/main/Gr%C3%A1ficas/Presupuestos.jpg)