# Resultados de aprendizaje: lenguajes de marcas

## a) Se han identificado las características generales de los lenguajes de marcas

En mi currículum te demuestro que he entendido las características de los lenguajes de marcas porque lo hice en **XML** y, además, hemos trabajado con **Markdown** y **JSON**.

Me he dado cuenta de que, aunque cada uno se escribe distinto, los tres hacen lo mismo: usan marcas para organizar la información.

- En **XML** puse etiquetas como `<nombre>`.
- En **Markdown** se usan símbolos como `#` para los títulos.
- En **JSON** se escribe algo como `"nombre": "Ana"`.

También he visto que los tres son simples archivos de texto, que los puedo abrir con cualquier editor y que los entiende tanto una persona como un programa.

## b) Se han reconocido las ventajas que proporcionan en el tratamiento de la información

He entendido que los documentos de marcas guardan la información de forma estructurada y por lo tanto permitirán a mis aplicaciones leer los datos de manera ordenada, sin tener que adivinar dónde está cada cosa.

Por ejemplo, en mi currículum en **XML**, un programa puede encontrar mi nombre buscando la etiqueta `<nombre>`, sin importar dónde esté en el archivo.

Estas son las ventajas que he visto:

- **Orden**: cada dato tiene su lugar y su nombre (una etiqueta en XML, una clave en JSON, un título en Markdown).
- **Fácil de reutilizar**: con los mismos datos puedo hacer una web, un PDF o una lista, sin escribirlos otra vez.
- **Compartir información**: al ser texto plano, puedo pasar el archivo a otra persona o a otra aplicación y lo entenderá igual.
- **Comprobar que está bien**: con un **XSD** puedo validar que mi XML tiene la estructura correcta y no faltan datos.

## c) Se han clasificado los lenguajes de marcas e identificado los más relevantes

En la clase hemos aprendido cuatro lenguajes de marcas: **Markdown**, **JSON**, **XML** y **XSD**.

- El lenguaje **Markdown** sirve para escribir texto con formato de forma sencilla, como en un README o unas notas.
- El lenguaje **JSON** sirve para guardar e intercambiar datos entre aplicaciones, usando pares clave-valor como `"nombre": "Ana"`.
- El lenguaje **XML** sirve para guardar datos con etiquetas que elijo yo, como hice en mi currículum con `<nombre>`.
- El lenguaje **XSD** sirve para definir cómo tiene que ser un XML y comprobar que está bien hecho.

Si los clasifico por lo que hacen:

| Tipo | Lenguajes |
|---|---|
| Para escribir documentos con formato | Markdown |
| Para guardar e intercambiar datos | JSON, XML |
| Para definir y validar la estructura | XSD |

Los más relevantes son **XML** y **JSON**, porque se usan mucho para compartir datos entre programas y páginas web.

## d) Se han diferenciado sus ámbitos de aplicación

Cada lenguaje se usa en sitios distintos, según lo que necesita cada uno.

- **Markdown**: se usa para escribir documentación, notas y archivos README en proyectos o en páginas web como GitHub.
- **JSON**: se usa para enviar datos entre una web y un servidor (APIs), y también en archivos de configuración de aplicaciones.
- **XML**: se usa para guardar datos estructurados, como mi currículum, y para intercambiar información entre sistemas distintos, por ejemplo en facturas electrónicas o ficheros de configuración.
- **XSD**: se usa junto con XML, para comprobar que un documento tiene la estructura correcta antes de que lo use un programa.

Por ejemplo, si quiero escribir las instrucciones de un proyecto uso **Markdown**, pero si quiero guardar los datos de mi currículum para que los lea un programa uso **XML** o **JSON**.

## e) Se ha reconocido la necesidad y los ámbitos específicos de aplicación de un lenguaje de marcas de propósito general

**XML** es un lenguaje de propósito general porque no tiene etiquetas fijas: cada persona puede crear las suyas según lo que necesite. En mi currículum yo elegí `<nombre>` y `<estudios>`, pero otra persona podría usar `<cliente>` o `<producto>` para otra cosa.

Por ejemplo, un XML de mi currículum y un XML de una factura se escriben igual (etiquetas abiertas y cerradas), pero cada uno tiene sus propias etiquetas, adaptadas a su ámbito.

La necesidad de un lenguaje así es que no hace falta inventar uno nuevo para cada caso: se usan las mismas reglas y se adaptan a lo que cada uno necesita.

## f) Se han analizado las características propias de diferentes lenguajes de marcas

Cada lenguaje tiene su propia forma de escribirse y sus propias características.

**Markdown**
- Tiene una sintaxis muy sencilla: `#` para títulos, `*` o `-` para listas y `**texto**` para negrita.
- Es fácil de escribir y de leer, incluso sin convertirlo.

**JSON**
- Guarda los datos en pares clave-valor, como `"nombre": "Ana"`.
- Usa llaves `{}` para los objetos y corchetes `[]` para las listas.
- Admite tipos de datos básicos: texto, números, verdadero/falso (`true`/`false`) y `null`.

**XML**
- Usa etiquetas de apertura y cierre, como `<nombre>Ana</nombre>`.
- Los elementos se pueden anidar, formando una jerarquía con un elemento raíz.
- Permite atributos, como `<estudio tipo="grado">`.
- Las etiquetas las elijo yo, por eso es extensible.

**XSD**
- Está escrito con la sintaxis de XML.
- Define qué elementos puede tener un XML, de qué tipo son los datos (texto, número, fecha) y cuántas veces pueden aparecer.

Por ejemplo, el mismo dato se escribe distinto en cada uno:

| Lenguaje | Ejemplo |
|---|---|
| Markdown | `# Ana` |
| JSON | `{ "nombre": "Ana" }` |
| XML | `<nombre>Ana</nombre>` |
| XSD | `<xs:element name="nombre" type="xs:string"/>` |

## g) Se ha identificado la estructura de un documento y sus reglas sintácticas

Cada lenguaje tiene su propia estructura y unas reglas que hay que respetar para que el documento funcione.

**XML**
- Puede empezar con un prólogo: `<?xml version="1.0" encoding="UTF-8"?>`.
- Tiene un **único elemento raíz** que contiene a todos los demás. En mi currículum es `<curriculum>`.
- Toda etiqueta que se abre se tiene que cerrar.
- Las etiquetas deben estar bien anidadas: la última que se abre es la primera que se cierra.
- Los valores de los atributos van entre comillas.
- Distingue mayúsculas y minúsculas: `<Nombre>` no es lo mismo que `<nombre>`.

**JSON**
- Un documento empieza con un objeto `{}` o una lista `[]`.
- Las claves van siempre entre comillas dobles.
- Los elementos se separan con comas, pero no puede haber una coma después del último.

**Markdown**
- Es mucho más flexible: los títulos empiezan con `#`, las listas con `-` o `*` y el texto en negrita va entre `**`.
- Si te equivocas, no da error: simplemente no se ve con el formato esperado.

**XSD**
- Sigue las reglas de XML y además define la estructura que tiene que tener otro documento XML.

Por ejemplo, este XML es correcto porque tiene raíz y todo está cerrado:

```xml
<curriculum>
  <nombre>Ana</nombre>
</curriculum>
```

Y este es incorrecto porque falta cerrar `<nombre>`:

```xml
<curriculum>
  <nombre>Ana
</curriculum>
```

## h) Se ha contrastado la necesidad de crear documentos bien formados y la influencia en su procesamiento

Un documento está **bien formado** cuando cumple todas las reglas de sintaxis de su lenguaje. Esto es muy importante porque los programas que leen estos archivos (los *parsers*) son estrictos: si hay un error, no intentan adivinar lo que quería decir, sino que **rechazan el documento** y no lo procesan.

**¿Qué pasa si no está bien formado?**

- En **XML**, si falta cerrar una etiqueta, el programa da un error y no puede leer ningún dato del archivo.
- En **JSON**, una coma de más al final o unas comillas que faltan hacen que el programa no pueda leerlo.
- En **Markdown** no da error, pero el texto puede verse mal, sin el formato esperado.

Por ejemplo, este XML no está bien formado porque `<nombre>` no se cierra y el programa lo rechazaría:

```xml
<curriculum>
  <nombre>Ana
</curriculum>
```

**Bien formado y válido no es lo mismo:**

- **Bien formado**: cumple las reglas de sintaxis (todo cerrado, un solo elemento raíz, bien anidado).
- **Válido**: además cumple las reglas de su **XSD** (por ejemplo, que exista `<nombre>` y que `<edad>` sea un número).

Un documento tiene que estar bien formado antes de poder ser válido.

Por eso es necesario crear documentos bien formados: así mis aplicaciones pueden leerlos sin errores y puedo fiarme de que los datos se van a procesar correctamente.

## i) Se han identificado las ventajas que aportan los espacios de nombres

Un **espacio de nombres** (*namespace*) sirve para darle a cada etiqueta un "apellido" que indica de dónde viene. Así se evitan confusiones cuando dos etiquetas se llaman igual pero significan cosas distintas.

**Ejemplo del problema:** en un mismo documento, `<titulo>` puede ser el título de un estudio (como "Grado en DAW") o el título de un libro. Sin espacios de nombres, el programa no sabría cuál es cuál.

**Cómo se usan:** se declaran con `xmlns` y se escriben con un prefijo.

```xml
<curriculum xmlns:edu="http://ejemplo.com/estudios"
            xmlns:lib="http://ejemplo.com/libros">
  <edu:titulo>Grado en DAW</edu:titulo>
  <lib:titulo>Aprendiendo XML</lib:titulo>
</curriculum>
```

Aunque las dos etiquetas se llaman `titulo`, el prefijo (`edu:` y `lib:`) deja claro que son distintas.

**Ventajas:**

- **Evitan conflictos** entre etiquetas con el mismo nombre.
- **Permiten mezclar vocabularios** de distintos orígenes en un mismo documento.
- **Se pueden reutilizar** lenguajes ya creados sin tener que inventar etiquetas nuevas.
- **Dejan clara la procedencia** de cada etiqueta.

Un ejemplo que ya hemos visto es el prefijo `xs:` en los **XSD** (`xs:element`, `xs:string`), que indica que esas etiquetas pertenecen al lenguaje XML Schema.
