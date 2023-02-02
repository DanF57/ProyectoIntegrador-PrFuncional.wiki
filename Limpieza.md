## Limpieza de tabla cast
```scala
def escapeMysql2(text: String): String = text
    .replaceAll("\"", "")
```
## Limpieza de tabla cast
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
## Columnas Tipo Texto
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