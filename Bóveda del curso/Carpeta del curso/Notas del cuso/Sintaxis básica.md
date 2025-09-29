> [!info] 
> A este punto ya sabemos como crear una nota y simplemente comenzando a usar el teclado, podemos comenzar a escribir nuestro primer párrafo; sin embargo es relevante hablar de las muchas otras características de edición y clasificación que nos brinda la escritura de [[Notas|notas]] en formato Markdown.
### Modos de edición y lectura
---
A la hora de dar formato al contenido de una nota, existen dos maneras de visualizarlo, cuyo uso depende de si continuaremos editándolo o no.
##### Modo de edición

De forma predeterminada, al crear y abrir una nota, su contenido puede ser editado, es decir, puede comenzar a escribir. En tal caso, se dice que dicha nota está en *Modo de edición*. 
##### Modo de lectura

Al completar una nota o considerar que por el momento no hace falta modificarla, puede cambiar al *Modo de lectura*. Esto evitará que pueda editar el contenido de la nota y sólo sea posible, como su nombre indica, leerlo. Además, como verá en secciones posteriores, modificará la manera en que ciertos elementos se visualizan.

Para entrar al modo de lectura dentro de una nota, seleccione el símbolo de libro:

![[Pasted image 20250928095705.png]]

Para volver al modo de edición, pulse el símbolo de lápiz que aparece justo en la misma posición luego de seleccionar al libro.

Una forma alternativa de alternar entre los modos de edición y lectura, más rápida, es utilizar el comando `Ctrl + E`.

El modo en que se encuentra una nota depende de cómo la dejó la última vez que la abrió, y es independiente en cada nota. Esto para permitir que algunas notas puedan considerarse "terminadas" y otras no.
### Saltos de línea y espacios

^494b60
---
Los párrafos son la base de la escritura en **Obsidian** y estos forman por si mismo un solo bloque, cada que se realiza un salto de línea, este representa un nuevo bloque. 
#### Saltos de línea

Para lograr un salto de línea pulse la tecla `Enter`. Esto le permitirá escribir en un nuevo renglón. Sin embargo, una diferencia entre el comportamiento usual de estos saltos de línea reside en la forma en que se visualizan varios de ellos al pasar al modo lectura.

Considérese por ejemplo el siguiente texto:

```
Este texto es de prueba

Esta línea esta separada de la anterior linea de texto con dos veces Enter


Si se usa más de dos vez la tecla Enter, al cambiar al modo lectura solo aparecerán dos espacios
```

Al pasar a modo lectura, este tendrá la apariencia:

![[Pasted image 20250928104700.png]]

En otras palabras, al pasar al modo lectura, no importa si hizo 4 saltos de línea, sólo se mostrarán como 2.
#### Espacios

En el caso de los espacios pasa lo mismo. Un espacio se logran con la pulsando la tecla `espacio`. Si intenta utilizar más más de un espacio para separar dos palabras, al entrar al modo lectura se visualizará como un solo espacio.

Por ejemplo, el texto siguiente:

```
Uno Dos  Tres   Cuatro
```

Se visualizará como:

![[Pasted image 20250928102753.png]]

### Títulos
---
Para la creación de títulos, basta con usar los caracteres `#` justo antes de la frase que desea convertir a título, seguidos de un espacio.

Existen diversos jerarquías de títulos, que dependen del número de caracteres `#` que preceden a la frase. Así, un sólo símbolo `# ` generará un título más grande que seis (`######`).

Por ejemplo:

```
# Título 1
## Título 2
### Título 3
#### Título 4
##### Título 5
###### Título 6
```

Producirá los siguientes títulos:
# Título 1
## Título 2
### Título 3
#### Título 4
##### Título 5
###### Título 6

En caso de que en un momento dado no se requiera el contenido de un título, puede colapsarlo pulsando a la flecha `>` que aparece al acercar el cursor al título.
### Separadores
---
Un separador consiste simplemente una línea horizontal que permite separar bloques de texto, así como mejorar la apariencia de títulos. Ya ha podido visualizarlos en varias ocasiones, pues se han utilizado para señalar las subsecciones dentro de cada nota en este curso. 

![[Pasted image 20250928111208.png]]

Para crear un separador, en un renglón vacío con renglones vacíos arriba y abajo, escriba 3 veces cualquiera de los caracteres `-`, `*` o `_`. Es decir:

```
---

***

___
```

Cada conjunto de símbolos producirá un separador, como sigue:

---

Otra de las funciones de los separadores consiste en convertir líneas de texto en títulos sin necesidad de utilizar `#`. 

Para esto, escriba la línea que desee utilizar como título y en el renglón inmediatamente abajo utilice `---`, `***` o `___`. Esto producirá un título equivalente los títulos de segundo nivel:

```
Título 1
---

## Título 1
```

Es decir: 

Título 1
---
### Estilo de letra
---

> [!info] 
> Para escribir negritas, cursiva, resaltado y tachado, basta con agregar caracteres especiales antes y después del texto a modificar, o seleccionando el texto haciendo el atajo de teclado correspondiente, esta información se encuentra en la siguiente tabla:

| Tipo      | Sintaxis | Ejemplo       | Visualización | Atajo      |
| --------- | -------- | ------------- | ------------- | ---------- |
| Negritas  | `** **`  | `**Ejemplo**` | **Ejemplo**   | `Ctrl + B` |
| Cursiva   | `* *`    | `*Ejemplo*`   | *Ejemplo*     | `Ctrl + I` |
| Tachado   | `~~ ~~`  | `~~Ejemplo~~` | ~~Ejemplo~~   | NA         |
| Resaltado | `== ==`  | `==Ejemplo==` | ==Ejemplo==   | A elegir   |
También se puede crear combinaciones de estos estilos. Por ejemplo: `~~***==Ejemplo==***~~`, que  que se visualiza como: ~~***==Ejemplo==***~~. 

Si desea forzar a se vea algún carácter especial, como sucede con LaTeX, utilice `\` antes del carácter en cuestión, Por ejemplo: `\*Ejemplo\*`, lo cual se muestra como \*Ejemplo\*.

### Listas
---
> [!info] 
> La creación de listas también depende de caracteres especiales y combinaciones especiales que anteceden a un texto, esta sintaxis se puede contener en la siguientes subsecciones:
##### Lista

Se escriben mediante `- `, `* ` y `+ `, cuya sintaxis de se como `- Ejemplo` (el espacio es importante), y se puede visualizar como:

- Ejemplo

Si se desea hacer en la siguiente línea otro marcador del mismo estilo, basta con presionar `Enter`, justo al final de la ultima línea.

##### Lista numerada

Para crear una lista numerada, escriba numero y seguirlo de `.` o `)`, es decir, como `1. Ejemplo` o `1) Ejemplo`. Esto resulta en:

1. Ejemplo

2) Ejemplo

##### Caja de verificación

Para crear una caja de verificación (listas de tareas) utilice la combinación de símbolos `- [ ] `. No olvide los espacios. Un ejemplo de esto puede ser `- [ ] 1 kilo de tortillas`, que resulta en:

- [ ] 1 Kilo de tortillas.

 Haciendo clic sobre las cajas se marcan como completados y se muestran como:

- [ ] 1 Kilo de tortillas.
- [x] 1/2 Kilos de tomate.
- [x] 1/2 Kilo de limones.

Para crear listas de tareas más rápidamente, puede usar el comando `Ctrl + L` en su teclado. 

#### Listas anidadas

Para formar un lista anidada, basta con hacer un salto de línea con `Enter` desde el elemento donde se busque anidar y después usar `Tab`. Ejemplo:

```
1. Ejemplo <-- (estas aquí) 
   
Presionamos Enter y despues Tab, y obtendremos 
1. Ejemplo 
   1.
```

Es decir:
1. Ejemplo
	1. elemento anidado 

También se  combinar estilos de lista combinando sus respectivas sintaxis en cada nivel de la lista. Así: 

```
1. Ejemplo
	 - [ ] Cuadro
	 - [ ] Lista anidada
		 1) uno
		 2) dos
```

Se traduce a:

 1. Ejemplo
	 - [ ] Cuadro
	 - [ ] Lista anidada
		 1) Uno
		 2) Dos

### Notas al pie
---
Para añadir notas al pie, existen dos métodos.

El primero permite escribir el texto y la nota al pie en el mismo renglón, como sigue:

```
Un renglón^[Una nota al pie]
```

Esto en el modo de lectura se visualiza como:

![[Pasted image 20250928114611.png]]

El segundo requiere que la línea donde se ubica la nota al pie y su contenido sean distintos:

```
Texto en una línea[^2].

[^2]: Contenido en otra
```

Lo cual en el modo de lectura se ve como:

![[Pasted image 20250928114938.png]]
### Citas
---
Puedes escribir citas agregando el carácter `>` antes del respectivo texto. Un ejemplo es el siguiente:

```
> Nadie en el mundo, nadie en la historia ha conseguido nunca su libertad apelando al sentido moral de sus opresores.

\- Assata Shakur
```

Lo que se visualiza como:

> Nadie en el mundo, nadie en la historia ha conseguido nunca su libertad apelando al sentido moral de sus opresores.

\- Assata Shakur
### Comentarios 
---
Cuando se trabaja en modo edición, podes escribir texto que no se muestra al pasar al modo lectura. Esto se llama comentario, y se logra rodeando el texto que no se desea mostrar entre dos símbolos `%`:

```
Texto. %%Esto es un comentario sobre una línea%%

%%
Este es un comentario en bloque.
%%
```

Si escribiera lo anterior y cambiara al modo lectura, lo que vería sería:

![[Pasted image 20250928115619.png]]
## Siguientes pasos
---
Para este punto ya maneja lo indispensable para aprovechar la escritura de texto plano en sus notas. Sin embargo, estas puede ser complementadas con elementos como tablas, bloques destacados, expresiones matemáticas y código. Para aprender cómo agregarlos a sus notas, vaya a [[Sintaxis avanzada|sintaxis avanzada]].

Si desea regresar a la visión general del curso, pulse [[Visión general del curso|aquí]].