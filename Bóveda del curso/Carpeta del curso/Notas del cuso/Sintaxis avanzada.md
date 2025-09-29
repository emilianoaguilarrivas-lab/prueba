Ciertos contenidos se benefician de la posibilidad de agregar a nuestras [[Notas|notas]] elementos que van más allá del texto simple o sus presentaciones, estudiados en la [[Sintaxis básica|sintaxis básica]]. Ahora aprenderemos a crear elementos más elaborados que estructuran, modifican o cambian por completo la apariencia del texto, como lo son las tablas y entornos destacados, matemáticos y de código.
### Tablas
---
La creación de tablas utiliza barras verticales (`|`) para separar columnas y guines (`-`) para definir filas  encabezado. A continuación se muestra un ejemplo:

```
| Columna 1 | Columna 2 |
| ----- | ----- | 
| Fila 1, Columna 1 | Fila 1, Columna 2 |
| Fila 2, Columna 1 | Fila 2, Columna 2 |
```

Esto resulta en la siguiente tabla:

| Columna 1         | Columna 2         |
| ----------------- | ----------------- |
| Fila 1, Columna 1 | Fila 1, Columna 2 |
| Fila 2, Columna 1 | Fila 2, Columna 2 |
Sin embargo, esta sintaxis no es del todo rígida. Los siguientes ejemplos producen la misma tabla:

```
Columna 1 | Columna 2
----- | -----
Fila 1, Columna 1 | Fila 1, Columna 2
Fila 2, Columna 1 | Fila 2, Columna 2
```

```
Columna 1 | Columna 2
-- | --
Fila 1, Columna 1 | Fila 1, Columna 2
Fila 2, Columna 1 | Fila 2, Columna 2
```

```
| Columna 1 | Columna 2 |
| -- | -- | 
| Fila 1, Columna 1 | Fila 1, Columna 2 |
| Fila 2, Columna 1 | Fila 2, Columna 2 |
```

Una forma alternativa de crear tablas consiste en hacer clic derecho sobre la posición en la que se desea colocar una tabla, seleccionar **Insertar** y luego **Tabla**. Esto resultará en la siguiente tabla básica, donde puede comenzar a escribir directamente:

|     |     |
| --- | --- |
|     |     |
##### Manipulación de tablas y su contenido

Una vez creadas, es posible añadir nuevas columnas o filas acercando el cursor a las orillas derecha e inferior de la tabla, respectivamente, y seleccionar `+`.  Además, es posible reordenar filas y columnas acercando el cursor a las orillas izquierda y superior, seleccionando el símbolo de seis puntos y arrastrando.

Para alinear el contenido dentro de las columnas de una tabla, basta agregar dos puntos (`:`) a la fila que separa los encabezados como sigue:

```
Columna alineada a la izquierda | Texto centrado | Columna alineada a la derecha
:-- | :--: | --:
Contenido | Contenido | Contenido
Contenido | Contenido | Contenido
```

Lo que produce:

Columna alineada a la izquierda | Texto centrado | Columna alineada a la derecha
:-- | :--: | --:
Contenido | Contenido | Contenido
Contenido | Contenido | Contenido
### Entornos destacados
---
Un entorno destacado permite resaltar secciones dentro de una nota mediante un título propio y un color. Esto permite destacar definiciones clave, postulados, teoremas o casi cualquier otra cosa que desee. Por ejemplo:

> [!important] Primer postulado de la relatividad especial
> Las leyes físicas son independientes del marco de referencia inercial respecto al que se miden las variables que describen a cualquier sistema físico.

> [!important] Tabla importante
> Columna 1 | Columna 2
-- | --
Fila 1, Columna 1 | Fila 1, Columna 2
Fila 2, Columna 1 | Fila 2, Columna 2

Para lograr los destacados anteriores, la sintaxis es la siguiente:

```
> [!important] Primer postulado de la relatividad especial
> Las leyes físicas son independientes del marco de referencia inercial respecto al que se miden las variables que describen a cualquier sistema físico.
```

```
> [!important] Tabla importante
> Columna 1 | Columna 2
-- | --
Fila 1, Columna 1 | Fila 1, Columna 2
Fila 2, Columna 1 | Fila 2, Columna 2
```

##### Destacados retraíbles

Si además incluye un signo `-` justo después del corchete de cerrado (`]`), obtiene un entorno retraíble, lo que puede servir como práctica activa al estudiar:

```
> [!important]- Primer postulado de la relatividad especial
> Las leyes físicas son independientes del marco de referencia inercial respecto al que se miden las variables que describen a cualquier sistema físico.
```

Esto produce:

> [!important]- Primer postulado de la relatividad especial
> Las leyes físicas son independientes del marco de referencia inercial respecto al que se miden las variables que describen a cualquier sistema físico.

##### Destacados sin cuerpo o título

Si omite el cuerpo del entorno, se creará un destacado que consiste únicamente en un título. Si por otro lado omite el título, se asignará en un título genérico.

```
> [!important] El *Sidereous nuncios* de Galileo reporta sus primeras observaciones realizadas con el telescopio.
```

> [!important] El *Sidereous nuncios* de Galileo reporta sus primeras observaciones realizadas con el telescopio.

```
> [!important] 
> Si bien Galileo no creó el telescopio, él fue el primero en utilizarlo en la observación astronómica.
```

> [!important] 
> Si bien Galileo no creó el telescopio, él fue el primero en utilizarlo en la observación astronómica.

##### Tipos de destacados

En la sintaxis anteriores, `important` define el símbolo que aparece junto al título del entorno y color, así como el título genérico que se mostrará en caso de omitirlo. Otros entornos y sus respectivas sintaxis incluyen:

> [!abstract]-
> ```
> >[!abstract]
> ```

> [!info]-
> ```
> >[!info]
> ```

> [!todo]-
> ```
> >[!todo]
> ```

> [!success]-
> ```
> >[!success]
> ```

> [!question]-
> ```
> >[!question]
> ```

> [!warning]-
> ```
> >[!warning]
> ```

> [!failure]-
> ```
> >[!failure]
> ```

> [!danger]-
> ```
> >[!danger]
> ```

> [!bug]-
> ```
> >[!bug]
> ```

> [!example]-
> ```
> >[!example]
> ```

> [!quote]-
> ```
> >[!quote]
> ```

^7c5026
##### Anidamiento de destacados

Entre los elementos que pueden ser resaltados utilizando entornos destacados, se incluyen estos mismos. Esto permite anidar entornos destacados como sigue:

```
> [!important] Teorema
> Teorema clave dentro de cierta rama de las matemáticas
> > [!info]- Demostración
> > Demostración larga y complicada que, para nuestra suerte, requiere conocimiento en varias ramas de las matemáticas
```

Esto resulta en:

> [!important] Teorema
> Teorema clave dentro de cierto ámbito de las matemáticas
> > [!info]- Demostración
> > Demostración larga y complicada que, para nuestra suerte, requiere conocimiento en varias áreas.
### Expresiones matemáticas
---
Una función clave de Obsidian es la posibilidad de escribir y vusualizar expresiones matemáticas. Esto se logra siguiendo la notación usual de LaTeX.

Para añadir una expresión a una línea de texto, rodéela con símbolos de pesos (`$`). Por ejemplo:

```
Sea $F: U \longrightarrow \mathbb{R}^{m}$ un campo vectorial definido en el abierto $U \subseteq \mathbb{R}^{n}$. 
```

Genera: Sea $F: U \longrightarrow \mathbb{R}^{m}$ un campo vectorial definido en el abierto $U \subseteq \mathbb{R}^{n}$. 

Si por otro lado prefiere agregar una expresión en un bloque independiente, como lo haría en LaTeX, utilice dobles signos de pesos `$$`:

```
$$ F(a+v)= F(a) + T_{a}(v) + \lVert v \rVert E_{a}(v) $$  
```

Produce: $$F(a+v)= F(a) + T_{a}(v) + \lVert v \rVert E_{a}(v)$$
### Código
---
Además de la visualización de expresiones matemáticas, Obsidian permite la escritura de texto en formato de código. Esto también puede hacerse dentro de una línea de texto o en su propio bloque.
##### Código entre líneas

Para mostrar código con su respectivo formato, utilice comillas invertidas (`` ` ``), como sigue:

```
En Python, la función `len` proporciona el tamaño de una cadena de texto dada.
```

Esto se mostrará como: En Python, la función `len` proporciona el tamaño de una cadena de texto dada.

Si desea utilizar mostrar comillas invertidas dentro de una línea de código, rodéelas entre comillas invertidas dobles. Sólo asegúrese de que haya al menos un espacio alrededor de cada grupo de comillas invertidas. 

Es decir, para mostrar  `` ` ``,  `` ``` ``, `` ```` ``, `` ````` ``, etc., utilice lo siguiente dentro de su línea de texto:

```
`` ` ``
```

```
`` ` ``
```

Note, sin embargo, que no es posible escribir doble comillas invertidas siguiendo la misma sintaxis.
##### Bloques de código

Para mostrar bloques de código independientes, rodee el bloque al que desee asignarle dicho formato con triples comillas invertidas (`` ``` ``). Es decir:

![[Pasted image 20250926125744.png]]

Resulta en:

```
frase = '¡Hola, mundo!'
print(frase)
```

En este caso, es posible mostrar comillas invertidas dobles y simples, de forma usual:

![[Pasted image 20250926130147.png]]

![[Pasted image 20250926130200.png]]

Generan:

```
`
```

```
``
```

Sin embargo, cualquier otra cantidad de comillas invertidas produce comportamientos indeseados.
##### Coloreado de sintaxis de código

Para el caso de bloques de código, Obsidian permite visualizar el sintaxis de código propio al lenguaje utilizado. Esto se logra escribiendo el nombre lenguaje tras el primer triplete de comillas invertidas:

![[Pasted image 20250926130743.png]]

Lo que se muestra como:

```python
frase = '¡Hola, mundo!'
print(frase)
```

Para una lista completa de las sintaxis de color disponibles, véanse los [lenguajes soportados](https://prismjs.com/#supported-languages).
### Siguientes pasos
---
Establecida la sintaxis a seguir para trabajar dentro de notas individuales, aprenderemos a relacionar o combinar varias de ellas a través de [[Enlaces|enlaces]]. 

Si desea regresar a la visión general del curso, pulse [[Visión general del curso|aquí]]. 



