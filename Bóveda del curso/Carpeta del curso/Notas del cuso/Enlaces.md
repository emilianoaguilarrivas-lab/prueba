
> [!faq] ¿Qué es un enlace?
> Un **enlace** o también conocido como **hipervínculo** es un elemento en una [[Notas|nota]] que te lleva a otro archivo (nota, pdf, imagenes, mp3, etc) al hacer clic sobre el; este elemento puede pensarse como un puente digital que permite conectar dos puntos distintos.

^26c0b7

En ***Obsidian***, estos **enlaces** permiten la creación de una **red de conocimiento[^1]** mediante como se vinculen y relacionen las notas a través de los **enlaces**.

[^1]: Cuando se habla de una red de conocimiento se hace referencia a algo como un glosario propio estructurado según el uso y conveniencia de la persona, un punto de comparación es al mismo estilo de Wikipedia.

## Estructura de enlaces 
---
Los enlaces son herramienta nativa del formato *Markdown*, sin embargo para todo el uso interno de ***Obsidian*** tienen otro formato aceptado:

> [!info] **Formato *Markdown***
> Este formato tiene la siguiente **sintaxis**:
> - `[Visión general del curso](Visión%20general%20del%20curso.md)`
> 	- Y se ve como: [Visión general del curso](Visión%20general%20del%20curso.md).
>  En este formato lo que se encuentra entre `[]` es como se mostrará el enlace, y lo que esta entre `()` es la ruta del archivo. Tambien es bastante rebuscado para enlazar notas internas, sin embargo su utilidad saldrá al referenciar links de internet, o incluso para hacer enlaces a otras bóvedas.

^dae959


> [!info] **Formato *Wikilink***
> Este formato tiene la **sintaxis**: 
> - `[[Visión general del curso]]`
> 	- Y se ve como: [[Visión general del curso]].
> 	  Este formato es el que por defecto tiene **Obsidian**, sin embargo este formato solo es para archivos locales de la [[Bóvedas|bóveda]] de Obsidian en la que se este trabajando.
> 	- Una ventaja es que al momento de escribir `[[]]` y comenzar a rellenar, aparecerá una venta de autocompletado que, según lo que escribas, te mostrará los archivos a los que puedes referenciarte, siempre y cuando estén en tu propia bóveda.
> 	  ![[Pasted image 20250925171829.png]]

^62de6e

### Enlaces internos 
---
Ya se mencionó que por defecto **Obsidian** acepta dos tipos de enlaces, sin embargo el que es usado para enlazar archivos internos es `[[]]`, esto debido a la facilidad de referencia y la pestaña de autocompletado, de esta manera puedes referenciar cualquier archivo (en los formatos aceptados) dentro de la bóveda, pero particularmente su uso principal es para referenciar otras [[Notas|notas]] ya creadas, esto para construir el una red de conocimiento.
La sintaxis ya de discutió en la sección superior [[Enlaces#^62de6e|formato Wikilink]]. 

#### Enlaces internos a notas no creadas

^9a4968

Se hablo de referenciar, notas ya existentes; pero ¿Si deseo referencia a un archivo que después voy a crear, pero por el momento no existe?, esto es posible gracias a los enlaces fantasmas.

En el caso de no existir tal nota, basta con escribir en la sintaxis usual para enlaces el nombre nota que se plena crear y enlazar, la sintaxis sería la siguiente: 
```
[[Nueva nota]]
```
Suponiendo que es nota no existe, la veremos de la siguiente forma:
![[Pasted image 20250925173349.png]]

> [!important] 
> A comparación de las notas existentes, este tiene un color más tenue, indicando que no existe esa nota, sin embargo, al hacer clic sobre este enlace fantasma, automáticamente se creara una nota nueva que llevara como título el nombre del enlace fantasma; esta nueva nota se guardará por defecto en la ruta más corta de la bóveda.

#### Edición de vista de enlaces
Al momento de usar  un enlace, como ejemplo `[[Vísión general del curso]]` este enlace aparecerá con el nombre completo de la nota o archivo referenciado, esto puede cambiarse y hacer que la referencia al mismo archivo tenga otro nombre, esto usando la barra vertical `|` mediante la sintaxis: 
- `[[nota a referenciar|Nombre a mostar]]`
un ejemplo es `[[Visión general del curso|temas del curso]]`, lo que se puede visualizar como: [[Visión general del curso|temas del curso]]. Y al hacer clic a este enlace, nos mandará a la nota "Visión general del curso", incluso cuando el nombre mostrado no sea el de la nota a enlazar.

#### Visualizador de enlaces
Al momento incluir un enlace el una nota, notamos que solo aparece el texto de enlace en morado, sin embargo, existe una forma de que en la nota actual, se despliegue la nota referenciada, y esto se logra agregando `!` justo antes del enlace o sea `![[]]`; un ejemplo es 
- `![[Instalación y ejecución de Obsidian]]`
Esto mostrara sobre la nota actual, lo que contiene el archivo enlazado, y se ve cómo ![[Instalación y ejecución de Obsidian]]

> [!important] 
> Otras formas de visualizar enlaces sobre la misma nota trabajada, dependen de si estamos en modo edición, o modo de lectura
##### En modo edición
Bastara con mantener presionada la tecla `Ctrl` y poner el curso sobre un enlace, esto creará venta temporal donde se visualiza la nota enlazada, y se ve como:
![[Pasted image 20250925183652.png]]
##### En modo lectura
Bastara con sobreponer el cursor en el enlace para que se muestre la nota como en la anterior imagen.

#### Enlaces a fragmentos de notas y archivos
##### Por títulos
Al momento de crear un enlace, podemos evitar enlazar toda la nota, y solo enlazar alguna sección (dividida por título); para lograr esto se usa un `#` y se sigue la sintaxis 
- `[[Sintaxis básico#Aqui va la sección]]`
Al escribir el `#`, justo después se nos abrirá un menú de autocompletar para buscar la sección deseada, esto se ve como:
![[Pasted image 20250925184757.png|300]]
Y se ve en la nota como [[Sintaxis básica#Citas]], el caso de no querer que aparezca todo eso, basta con usar lo aprendido con el uso de `|` e incluso si queremos que su muestre con `!`.

##### Por elementos
Para enlazar ya no un título completo, sino, solo un elemento (párrafo, ecuación, imagen, etc) de la nota, basta con seguir el mismo razonamiento que usando `#` con los tirulos, pero en vez de usar el símbolo numeral, usar `#^`, cuya sintaxis es ve como:
- `[[Sintaxis básico#^aqui el elemento]]`
Justo después de escribir `^`, se nos abrirá un venta de autocompletado para buscar en la nota que se desea enlazar, y se ve como
![[Pasted image 20250925185451.png|400]]
Y se ve en la nota como [[Sintaxis básica#^494b60]]; esta referencia creara un marcador (el codigo después de ^) en la nota enlazada, y se ve como
![[Pasted image 20250925185725.png|200]]

### Enlaces externos y enlaces a archivos distintos de notas
---

> [!info] 
> Ya se hablo de los puntos más característicos de enlaces para notas internas, sin embargo, **Obsidian** amplia sus posibilidades a enlazar pdf, archivos de audio, imágenes, etc. E incluso fuera de la aplicación enlazar a paginas de internet.

#### Enlaces a archivos distintos de notas
Para poder hacer estos enlaces, es necesario tener estos archivos guardados dentro de la bóveda para pdfs, archivos de audio, imágenes e incluso también bastará con copiar y pegar.

> [!question] PDF
> Para enlazar pdfs, basta con abrir la sintaxis de enlace `[[]]` y desde el autocompletar, elegir el archivo con la extensión pdf, como ejemplo es:
>- `[[Introducción_cálculo_de_variaciones__definitivo_ (1).pdf|calculo de variaciones]]`
>Lo que se ve como [[Introducción_cálculo_de_variaciones__definitivo_ (1).pdf|calculo de variaciones]], nótese que la edición y apariencia del enlace se edita igual que los enlaces internos, incluso agregando `#` podemos referenciar por número de hoja, como ejemplo 
>- `[[Introducción_cálculo_de_variaciones__definitivo_ (1).pdf#page=45|Página 45]]`
y se ve como: [[Introducción_cálculo_de_variaciones__definitivo_ (1).pdf#page=45|Página 45]]. 
La visualización de estos archivos funciona con lo que ya se hablo de `!` y el `Ctrl` con cursor.

> [!question] Imagenes
> Para enlazar a un archivo de imagen que ya esta en la bóveda, se sigue la misma dinámica del pdf, como ejemplo `[[Mauricio (1).jpg]]`, y se ve como [[Mauricio (1).jpg]]. 
> 
> Otra posibilidad es que si queremos mostrar la imagen directamente en la nota, basta con copiar y pegar para que la imagen aparezca y automáticamente se guardará en la bóveda; un ejemplo es el siguiente 
> ![[IMG_20250918_120514.jpg|300]]
> Es importante mencionar que se puede ajustar el tamaño de imagen poniendo el numero de pixeles después de `|`; por ejemplo, la anterior imagen al pegarla se genera el siguiente comando, y solo se le agregó el ajuste de tamaño:  `![[IMG_20250918_120514.jpg|300]]`.

> [!question] Archivo de audio
> Aquí es la misma dinámica de los anteriores, se puede copiar y pegar el archivo de audio directamente para que lo muestre, como ejemplo es:
>  ![[Gran Vals F. Tarrega.mp3]]
>  O si ya existe en la bóveda, y solo se quiere enlazar se puede escribir `[[Gran Vals F. Tarrega.mp3|Nokia tone]]` y se ve como [[Gran Vals F. Tarrega.mp3|Nokia tone]]

#### Enlaces a paginas web
Para hacer enlaces a pagina web, usaremos el formato de enlaces [[Enlaces#^dae959|Markdown]], entonces para pegar un link tomaremos la siguiente sintaxis: 

- `[Link](https://www.youtube.com/watch?v=MTt8UcQu5zE)`

Lo cual se ve como [Link](https://www.youtube.com/watch?v=MTt8UcQu5zE), donde el ícono después del enlace indica que es externo. 

Este tipo de enlaces, también nos permite visualizar la pagina (la mayoría de veces), y basta con agregar `!` como `![]()`; tomaremos como ejemplo el enlace ya creado 
- `![Link](https://www.youtube.com/watch?v=MTt8UcQu5zE)`
y se ve como:
![Link](https://www.youtube.com/watch?v=MTt8UcQu5zE)

## Pasos siguiente
---
A esta punto ya se comprende la estructura básica y especializada de creación de notas, y como estructurar una red de conocimientos con enlaces; ahora es momento de comprender el entorno que rodea las notas, y es la [[Interfaz de Obsidian|interfaz de usuario]].

Si desea regresar a la visión general del curso, pulse [[Visión general del curso|aquí]].

