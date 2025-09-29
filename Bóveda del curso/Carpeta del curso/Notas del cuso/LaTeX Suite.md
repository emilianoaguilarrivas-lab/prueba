**LaTeX Suite** es un complemento para Obsidian diseñado para hacer la escritura de matemáticas (usando LaTeX) mucho más rápida y eficiente. En lugar de escribir cada comando a mano, este plugin automatiza gran parte del proceso con fragmentos de código (snippets), autocompletado y atajos de teclado. Es una herramienta **esencial** para estudiantes y profesionales de ciencia, ingeniería y matemáticas.
## ¿Por qué usarlo?
---

- **Velocidad**: Reduce drásticamente el tiempo que toma escribir ecuaciones complejas.
- **Precisión**: Ayuda a evitar errores de sintaxis al autocompletar comandos y entornos.
- **Fluidez**: Permite mantener el flujo de pensamiento sin tener que detenerse a recordar un comando específico de LaTeX.
## Funciones clave y cómo Usarlas
---
### Snippets (Fragmentos de Código)

Esta es la función más útil. Escribes una abreviatura y al presionar la **barra espaciadora**, se expande en un comando o entorno completo de LaTeX.
#### Creación de entornos matemáticos
Ya se hablo de los entornos matemáticos la nota de [[Sintaxis avanzada|sintaxis avanzada]], los cuales se abren con `$` permiten la escritura en formato *LaTeX*, pero incluso la creación de estos entornos esta simplificada con los Snippets:
- Para abrir el entorno matemático sobre una línea bastara con teclear `mk` y esto generará `$ $` y colocará el cursor automáticamente entre los signos, directo para comenzar a escribir.
- Para abrir el bloque de entorno matemático, bastará con teclear `md` y generará 
  ```
	$$
		
	$$
    ```
	y se colocará el cursor automáticamente entre los signos.
	
#### Algunos ejemplos prácticos dentro del entorno matemático

- **Fracciones**: Escribe `//` y se convertirá en `\frac{ }{ }`, dejando el cursor en el numerador, bastara con presionar `Tab` y  te mandará al denominador.
	- Otra forma es escribir `/` después de algún carácter que se coloque en el numerador, como ejemplo es: `a/`, lo que genera `\frac{a}{ }`
- **Vectores**: Escribe `vec` y se convertirá en `\vec{ }`.
- **Raíz cuadrada**: Escribe `sq` y se convertirá en `\sqrt{ }`.
- **Sumatoria**: Escribe `sum` y se convertirá en `\sum`.
	- Escribe `sum` y presiona `Tab` y se convertirá en `\sum_{i=1}^{N}`.
- **Potencia:** Escribe `rd` y se convertirá en `^{}` y el cursor estará entre los corchetes.
- **Subíndice:** Escribe `_` y se convertirá en `_{}` y el cursor estará entre los corchetes.
- **Más menos:** Escribe `+-` y se convertirá en `\pm`.
Existe una lista muy larga de estos atajos, y además puedes crear los tuyos, pero se hablará más adelante.

> [!todo] Ejercicio
>Intenta escribir la fórmula de la solución cuadrática `x = \frac{-b \pm \sqrt{b^2-4ac}}{2a}` usando solo snippets.

#### Autocompletado
Cuando empiezas a escribir un comando de LaTeX con `\`, el plugin te mostrará una lista de sugerencias. Además, facilita el uso de entornos matemáticos.

#### Movimiento del Cursor Inteligente
Una vez que un snippet se expande, como en `\frac{numerador}{denominador}`, puedes saltar fácilmente entre las secciones (del numerador al denominador) usando `Tab`

### Opciones avanzadas
Al momento de tener instalado y activo el complemento:
1. Ve a configuración
2. Baja hasta complementos comunitarios, y selecciona **LaTeX Suite**
En este punto verás el siguiente menú:
![[Pasted image 20250926210704.png]]
Aquí podemos ver todo el listado de comandos predefinidos para agilizar la escritura y su forma en la que están programados y tiene el siguiente formato:
- **trigger:** muestra la forma en como se escribe el atajo a sustituir.
- **replacement:** muestra el texto **LaTeX** que se sustituirá al escribir el respectivo **trigger**.
- **options:** esta parte tiene muchas funcionalidades pero lo relevante para este curso, será identificar aquellos que digan `mA` se activarán con solo teclearse el atajo, y los que tiene `m` o `rm` será necesario presionar `Tab` para activarlos

Se recomienda por su cuenta revisar la sección de opciones, dado que existe muchas opciones útiles que vale entender, aun que esto se sale de los objetivos de este curso.
*(En caso de no entender el funcionamiento de un comando, siempre es útil pedirle a alguna inteligencia artificial como Gemini o ChatGPT que te lo expliquen, e incluso para la creación de nuevos comandos.)*
## Conclusión
---
El plugin LaTeX Suite transforma Obsidian en un editor matemático de primer nivel. Invertir un poco de tiempo en aprender sus snippets y atajos principales te ahorrará incontables horas a largo plazo, permitiéndote tomar notas científicas de manera fluida y profesional.

Si desea regresar a la visión general del curso, pulse [[Visión general del curso|aquí]].

