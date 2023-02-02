## Limpieza de tabla cast
La función "escapeMysql2" recibe una cadena de texto y reemplaza todas las comillas dobles con una cadena vacía. Esto se hace para limpiezar los datos y evitar posibles problemas al insertar la información en la base de datos MySQL. Esta función no hace ninguna otra transformación adicional en la cadena de texto y solo se concentra en el reemplazo de un carácter específico.
```scala
def escapeMysql2(text: String): String = text
    .replaceAll("\"", "")
```
## Limpieza de tabla cast
La función "escapeMysql" es una función de limpieza de texto para ser utilizada en una base de datos MySQL. La función tiene como objetivo escapar caracteres especiales en el texto para evitar problemas de seguridad o errores al guardar el texto en la base de datos. Los caracteres especiales incluyen: \b, \n, \r, \t, \x1A, \x00, ' y ". La función reemplaza estos caracteres con su versión anterior, que comienza con "\".
```scala
  def escapeMysql(text: String): String = text
    .replaceAll("\\\\", "\\\\\\\\")
    .replaceAll("\b", "\\\\b")
    .replaceAll("\n", "\\\\n")
    .replaceAll("\r", "\\\\r")
    .replaceAll("\t", "\\\\t")
    .replaceAll("\\x1A", "\\\\Z")
    .replaceAll("\\x00", "\\\\0")
    .replaceAll("'", "\\\\'")
    .replaceAll("\"", "\\\\\"")
```
## Limpieza crew
Esta función replacePattern tiene como objetivo reemplazar valores de una cadena de texto que coincidan con un patrón específico. El patrón está definido como una expresión regular y se compone de tres partes diferentes.

* (:\\s'\"(.?)',): busca cadenas que comiencen con : seguido de un espacio, una comilla simple, una comilla doble y cualquier carácter (representado por .) seguido de otra comilla doble y una comilla simple.
* ([a-z]\\s\"(.?)\"\\s*[A-Z]): busca cadenas que comiencen con una letra minúscula, seguido de un espacio, una comilla doble, cualquier carácter y otra comilla doble, seguido de un espacio y una letra mayúscula.
* (\\s\"(.*?)\",): busca cadenas que comiencen con un espacio, una comilla doble, cualquier cantidad de caracteres (representado por .*) y otra comilla doble, seguido de una coma.
<p>Una vez definido el patrón, la función usa un bucle para buscar todas las coincidencias en la cadena original. <p>Por cada coincidencia, se reemplaza la cadena original por una nueva cadena donde se han reemplazado las comillas dobles por -u0022 y las comillas simples por -u0027. <p>El resultado final es la cadena reemplazada

```scala
  def replacePattern(original: String): String = {
    var txtOr = original

    val pattern: Regex = "(:\\s'\"(.?)',)|([a-z]\\s\"(.?)\"\\s*[A-Z])|(\\s\"(.*?)\",)".r
    for (m <- pattern.findAllIn(original)) {
      val textOriginal = m
      val replacementText = m.replace("\"", "-u0022").replace("'", "-u0027")
      txtOr = txtOr.replace(textOriginal, replacementText)
    }
    txtOr
  }
```
## Limpieza de ID cast 
Esta función hace una petición HTTP POST a la API de Meaningcloud para analizar un texto dado (dataRaw) y devolver información relevante sobre el mismo. El texto se envía en el cuerpo de la petición junto con algunos parámetros adicionales, como la clave de la API y el idioma en el que se encuentra el texto. La respuesta de la API se recibe en formato JSON y se devuelve como una "Option[String]" que puede ser "Some(texto)" si la respuesta es exitosa o "None" si la respuesta es errónea.

Además, antes de realizar la petición, la función espera 500 milisegundos utilizando el método "Thread.sleep(500)" para evitar posibles problemas de limitación de velocidad de la API.

```scala
  def names(dataRaw: String): Option[String] = {
    val response: Response = requests
      .post("http://api.meaningcloud.com/topics-2.0",
        data = Map("key" -> "903292c5e69738082bea48a1b22c3865",
          "lang" -> "en",
          "txt" -> dataRaw,
          "tt" -> "e"),
        headers = Map("content-type" -> "application/x-www-form-urlencoded"))
    Thread.sleep(500)
    if (response.statusCode == 200) {
      Option(response.text)
    } else
      Option.empty
  }
```
## Limpieza tabla movie
La función realiza un procesamiento previo de los valores de la fila de datos antes de asignarlos a los campos de la clase Movies. Por ejemplo, se utiliza la función escapeMysql para limpiar el campo original_title, y se utiliza StringContext.processEscapes para procesar escapes en el campo director.

Además, se realiza una conversión de tipo para cada campo. Por ejemplo, se convierte el campo id a Int, el campo index a Int, el campo budget a Long, etc. Si el valor está en blanco o vacío, se asigna un valor predeterminado en su lugar (por ejemplo, 0 para números, null para fechas).
```scala
val movieData = data
    .map(row => Movies(
      row("id").toInt,
      row("index") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0
        case valueOfRT => valueOfRT.toInt
      },
      row("budget") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0
        case valueOfRT => valueOfRT.toLong
      },
      StringContext.processEscapes(row("director")),
      escapeMysql(row("original_title")),
      row("title"),
      row("original_language"),
      row("keywords"),
      row("homepage"),
      row("overview"),
      row("popularity") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0.0
        case valueOfRT => valueOfRT.toDouble
      },
      row("status"),
      row("release_date") match {
        case valueOfRT if valueOfRT.trim.isEmpty => null
        case valueOfRT => valueOfRT
      },
      row("revenue") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0
        case valueOfRT => valueOfRT.toLong
      },
      row("runtime") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0.0
        case valueOfRT => valueOfRT.toDouble
      },
      row("tagline"),
      row("vote_average") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0.0
        case valueOfRT => valueOfRT.toDouble
      },
      row("vote_count") match {
        case valueOfRT if valueOfRT.trim.isEmpty => 0
        case valueOfRT => valueOfRT.toInt
      }))
```