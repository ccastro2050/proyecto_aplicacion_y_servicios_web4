# Identidad visual corporativa — qué es y por qué obliga al software

**Documento conceptual del curso**

---

## 1. Por qué esto aparece en un curso de programación

Porque la pantalla que usted construye **representa a una institución**, y
esa institución ya decidió cómo se ve. No es una decisión de quien programa.

El caso de este proyecto de aula es el normal en cualquier organización:
existe un **manual de identidad visual** —aquí,
un manual de marca adoptado por una resolución,
y el sistema tiene que cumplirlo igual que cumple cualquier otro requisito.

**Un color corporativo cambiado es un defecto**, no un detalle estético.

---

## 2. Los términos, que se confunden todo el tiempo

| Término | Qué es | En este proyecto |
|---|---|---|
| **Isotipo** | La parte **gráfica**, sin texto | El monte |
| **Logotipo** | La parte **escrita**: el nombre en su tipografía | «UNIVERSIDAD MONTE VERDE» |
| **Logosímbolo** | Los dos juntos | Lo que se usa normalmente |
| **Imagotipo** | Los dos juntos pero **separables** | — |
| **Isologo** | Los dos **fundidos**, inseparables | — |
| **Identidad visual** | El sistema completo: marca, colores, tipografías, reglas | El manual entero |
| **Imagen de marca** | Lo que la gente **percibe**. No se diseña: se gana | — |

La distinción entre **identidad** (lo que la organización emite) e **imagen**
(lo que el público percibe) viene de la literatura de identidad corporativa
y es la que explica por qué un manual no garantiza nada por sí solo:
ordena lo que se emite.

---

## 3. Qué lleva un manual de identidad visual

No hay una norma ISO que lo fije, pero los manuales reales coinciden en el
mismo conjunto, y el de este proyecto los tiene todos:

| Sección | Qué resuelve | Si falta |
|---|---|---|
| **Versiones del logosímbolo** | Horizontal, vertical, isotipo solo | Cada quien recorta el logo a su gusto |
| **Paleta** | Los valores exactos, en hex y RGB | «El verde de la universidad» pasa a ser cinco verdes |
| **Tipografía** | Familias autorizadas | Cada pantalla con una fuente distinta |
| **Tamaño mínimo** | Debajo de cuánto deja de leerse | Logos ilegibles en el pie de página |
| **Área de reserva** | Cuánto espacio libre alrededor | El logo pegado al borde o a otro logo |
| **Usos incorrectos** | Lo que está prohibido, con ejemplos | Discusiones sin final |
| **Escala de grises** | Qué hacer a una tinta | Conversiones automáticas que borran la marca |
| **Distribución de la página** | Regiones, ancho del contenido, márgenes, rejilla, espaciado, bordes y cómo se ve en pantallas pequeñas (§7) | Dos pantallas con los mismos colores que parecen de dos organizaciones |

El **área de reserva** y el **tamaño mínimo** son los dos que más se ignoran
y los que más delatan a un sistema hecho sin mirar el manual.

---

## 4. La accesibilidad no es opcional: el contraste se calcula

Un manual puede fijar colores bonitos que **no se pueden leer**. Por eso, en
software, la paleta se comprueba contra un criterio verificable.

Las **WCAG 2.2** —recomendación del W3C, versión vigente del 12 de diciembre
de 2024— fijan en su criterio **1.4.3 (Contraste mínimo, nivel AA)**:

| Qué | Relación mínima |
|---|---|
| Texto normal | **4.5:1** |
| Texto grande | **3:1** |
| Elementos que no son texto: bordes, iconos, controles (criterio 1.4.11) | **3:1** |

**«Texto grande» lo define la norma en puntos**, no en píxeles: desde
**18 pt**, o **14 pt en negrita**. En pantalla eso equivale a unos 24 px y
18,66 px respectivamente.

La relación se calcula con la **luminancia relativa** de los dos colores:

```
razón = (L_claro + 0.05) / (L_oscuro + 0.05)
```

donde `L` se obtiene linealizando cada canal y pesándolos
`0.2126·R + 0.7152·G + 0.0722·B`. La fórmula completa está en las WCAG y
**cualquiera puede rehacer la cuenta** — por eso es un requisito verificable
y no una opinión.

> **Haga la cuenta con los colores de este proyecto y verá que incomoda.** El
> manual de **Comercial Los Andes S.A.** —la empresa de este proyecto— fija
> cinco colores, y esto es lo que dan sobre el fondo:
>
> | Color | Hex | Sobre el fondo | Con blanco encima |
> |---|---|---|---|
> | azul cordillera | `#17495B` | **8,76** ✅ | 9,81 ✅ |
> | verde páramo | `#2F7D5C` | **4,46** ⚠ | 4,99 ✅ |
> | rojo anulada | `#B4402F` | **5,05** ✅ | 5,65 ✅ |
> | piedra | `#4A4A4A` | **7,92** ✅ | 8,86 ✅ |
> | **ámbar cosecha** | `#E39B2D` | **2,09** ❌ | 2,34 ❌ |
>
> **El ámbar no sirve para texto, ni para llevar texto encima.** Ni para texto
> normal (pide 4,5), ni para texto grande, **ni siquiera para un borde o un
> icono** (piden 3): 2,09 no llega a ninguno de los tres umbrales.
>
> Eso **no** es un defecto de la paleta. Un ámbar cálido es perfecto como
> **acento** —el triángulo del isotipo, un realce—, que es para lo que se
> escogió. La pantalla solo le exige un número cuando se le pone texto encima o
> se usa para **informar algo**.
>
> **Y en este proyecto eso se incumplió, de verdad.** El borde del campo
> enfocado —que es un **indicador de interfaz** y pide 3— estaba en ámbar:
> **2,09**. Alguien que distinga mal los colores no veía en qué campo estaba
> escribiendo. Hay dos salidas legítimas:
>
> 1. **Llevarlo a un color que sí cumpla.** Es lo que se hizo: el foco pasó a
>    `azul cordillera`, que da **8,76**.
> 2. **Definir una variante oscura del mismo matiz**, bajando la luminosidad
>    hasta pasar el umbral. No reemplaza al color de marca: **convive** con él.
>
> **Y el verde da 4,46, que se queda a cuatro centésimas del 4,5 — y eso no se
> redondea hacia arriba.** Para texto va en negrita o en tamaño grande; para un
> botón, con blanco encima, donde sí llega a 4,99.
>
> Un manual que dice «nuestros colores son accesibles» sin el número no dice
> nada. Y una aplicación que usa el color institucional para texto sin
> comprobarlo tampoco.

Y una regla que se deduce de lo anterior: **el color nunca es el único
portador de la información** (criterio 1.4.1). Un campo con error se marca en
rojo **y** con un mensaje; si solo cambia de color, quien no distingue ese
color no se entera.

---

## 5. Cuando **no hay** manual — que es el caso normal

Hasta aquí, este documento ha supuesto que existe un manual. **En este proyecto
NO existe**, y por eso §5 no es teoría: es lo que de verdad se hizo.

> **«Comercial Los Andes S.A.» es una empresa ficticia**, así que no hay
> departamento de comunicaciones al que pedirle el PDF ni resolución que citar.
> El manual de [`MANUAL_DE_MARCA.md`](../dominio/MANUAL_DE_MARCA.md) es
> **derivado**: se construyó siguiendo los cinco pasos de abajo, y lo dice en su
> primera línea.
>
> **Y eso es lo normal, no la excepción.** Al equipo le va a pasar lo mismo en su
> proyecto de aula.

> **Lo habitual es que la organización tenga una identidad visual y ningún
> documento que la describa.** Hay un logo en el sitio web, unos colores que
> «siempre se han usado», una tipografía que alguien eligió hace años, y nadie
> que pueda decir cuáles son exactamente.

**Y no tener manual no autoriza a inventar.** La identidad existe: está
repartida en piezas. Lo que hay que hacer es **reconstruirla y declarar que es
una reconstrucción**.

### Los cinco pasos

#### 1 · Reunir las fuentes, y anotarlas

| Fuente | Qué da | Cuánto vale |
|---|---|---|
| **El sitio web oficial** | Colores exactos del CSS, tipografías, el logo en su mejor versión | **Alta** — es lo que la organización publica hoy |
| **El archivo vectorial del logo** (`.svg`, `.ai`, `.eps`) | Proporciones, colores exactos, área de reserva | **La más alta**, si existe |
| **Papelería y plantillas** | Cómo se usa en impreso | Media |
| **Redes sociales** | El uso cotidiano | **Baja** — casi siempre las maneja alguien distinto y se desvía |
| **Señalización y fachadas** | El color físico | Baja para pantalla; el papel y el muro no son el monitor |

**Cada fuente se anota con su URL y su fecha de consulta.** Un manual derivado
sin sus fuentes no se puede comprobar ni actualizar.

#### 2 · **Medir, no estimar**

Esta es la parte que decide si el resultado sirve.

| Qué | Cómo se mide | Lo que NO vale |
|---|---|---|
| **Los colores** | Cuentagotas sobre el **vectorial**, o el valor calculado en el inspector del navegador | Sacarlo de una captura de pantalla: el JPEG **cambia los colores** |
| **Las tipografías** | El `font-family` **computado** en el inspector, no el declarado | Adivinar por parecido |
| **Las proporciones** | Sobre el archivo vectorial | Medir en píxeles sobre una imagen escalada |
| **El área de reserva** | La distancia mínima que respetan las piezas oficiales | Inventar un margen «que se vea bien» |

> **El error más común, y arruina el resultado:** tomar el color de un
> **pantallazo**. Un JPEG es compresión con pérdida, y un naranja institucional
> sale con tres valores distintos en tres capturas del mismo sitio. **Se toma
> del CSS o del vectorial, o no se toma.**

#### 3 · Contrastar entre fuentes, y **anotar la discrepancia**

Casi nunca coinciden. **Y eso no es un problema que resolver en silencio: es un
hallazgo que reportar.**

```
El azul del sitio web        #1B3A6B
El azul de la plantilla      #1C3C70
El azul de la señalización   #17356A
```

Lo que se hace: **elegir uno, decir cuál y por qué** —normalmente el del sitio
web, que es lo más actual y lo que más gente ve— **y dejar los otros escritos**.
Quien venga después necesita saber que había tres.

#### 4 · Escribirlo como **manual derivado**, con la advertencia arriba

El documento empieza así, y no en letra pequeña:

> **Esto no es el manual oficial de la organización.** Es lo que se pudo
> reconstruir de las fuentes que se listan abajo, en la fecha que se indica.
> Donde hubo discrepancias, se eligió un valor y se dejó constancia. **Si
> aparece un manual oficial, manda el manual.**

#### 5 · Someterlo a aprobación — y **si nadie aprueba, decirlo**

Se le pasa a quien pueda validarlo: comunicaciones, mercadeo, la gerencia, el
cliente. Y entonces pasa una de dos:

- **Lo aprueban** → deja de ser derivado y pasa a ser el manual.
- **Nadie responde** → **se deja escrito que nadie respondió**, con la fecha en
  que se pidió. Sigue siendo lo mejor que hay, y todo el mundo sabe qué es.

> **Lo que no vale es la tercera opción:** que el documento no diga nada, y en
> seis meses alguien lo cite como si fuera oficial.

### Lo que un manual derivado **no puede** inventarse

Hay cosas que solo la organización decide, y si no están, **se dice que no
están** en vez de rellenarlas:

- **Usos prohibidos.** Que nadie haya deformado el logo no significa que esté
  permitido.
- **El tamaño mínimo.** Se puede proponer uno **medido** —el más pequeño que
  aparece en piezas oficiales— diciendo que es una observación, no una norma.
- **Las versiones autorizadas** en negativo, en escala de grises, monocromo.
- **La denominación de dependencias.**

### Y lo que sí se puede añadir, aunque el manual oficial no lo traiga

**El contraste.** Un manual de 2010 no habla de WCAG porque no existía la
obligación. **Calcularlo y dejarlo escrito es aportar, no contradecir** — y si
al medirlo resulta que una combinación institucional no llega al 4,5:1, eso
**se reporta**: no se corrige el color de marca por cuenta propia, se cambia
**el uso**.

> **Es el mismo hallazgo que en este proyecto**, donde sí hay manual: el
> manual fija los colores, pero **no dice sobre cuál fondo va cada uno**. Esa
> decisión quedó del lado de quien programa, y por eso se calculó.

---

## 6. Cómo se lleva un manual al código

**La regla es una sola: los valores del manual van en un archivo aparte.**

En este proyecto ese archivo es
[`front_blazor/wwwroot/marca.css`](../../front_blazor/wwwroot/marca.css), y está
separado de `app.css` a propósito: **aquí van los valores que el manual fija;
allá va cómo se usan**.

```css
:root {
  --azul-cordillera: #17495B;   /* el principal: barra, títulos, botón primario */
  --verde-paramo:    #2F7D5C;   /* lo que salió bien */
  --rojo-anulada:    #B4402F;   /* lo que falló o se anuló */
  --piedra:          #4A4A4A;   /* texto corriente */
  --ambar-cosecha:   #E39B2D;   /* SOLO acento: nunca lleva texto */
  --niebla:          #F4F2EC;   /* el fondo */
}
```

Y las pantallas **usan la variable, nunca el valor**:

```css
/* bien */
.barra { background: var(--azul-cordillera); }

/* mal */
.barra { background: #17495B; }
```

Por qué importa:

| | Con el valor regado por el CSS | Con `marca.css` |
|---|---|---|
| La empresa cambia su azul | Buscar y reemplazar, y rezar | Se cambia **una línea** |
| ¿De dónde salió este color? | Nadie sabe | Del manual |
| ¿Está permitido usar este otro? | Se discute | **Si no está en `marca.css`, no** |

> **Y esto no es teoría: aquí se rompió.** Cuando se escribió el manual, `app.css`
> traía **cuatro colores de Bootstrap escritos a mano** —`#86b7fe` en el foco,
> `#0b5ed7` y `#0a58ca` en el botón primario, y `#6f42c1` en una barra del
> tablero—. Ninguno era de esta marca: eran los valores por defecto de Bootstrap,
> de cuando se copió el estilo.
>
> **Peor aún: había DOS estilos de foco distintos** —uno en `marca.css` y otro en
> `app.css`—, así que según el campo en que uno se parara veía uno u otro.
> **Tener dos es tener ninguno.**

Es la misma idea que sostiene el resto del curso: **separar lo que es una
restricción de lo que es una decisión**. El manual manda; el CSS obedece.

---

## 7. La distribución de la página: la otra mitad de la identidad

Un manual que solo trae colores, tipografías y logo deja la mitad del trabajo
sin decidir. **Dos pantallas con los mismos colores pueden verse como de dos
organizaciones distintas** si una tiene el contenido pegado a los bordes y la
otra lo tiene centrado con aire, si una pone el menú arriba y la otra a un
lado, si una usa tarjetas con borde y la otra sin borde.

A eso se le llama **distribución de la página**, o *layout*: **cómo se reparte
la pantalla y con qué medidas**. Igual que el color, es una decisión de la
identidad. No es gusto de quien programa, y va en el mismo archivo que los
colores.

### Los términos

| Término | Qué es | En este proyecto |
|---|---|---|
| **Regiones** | Las partes fijas de toda página: encabezado (*header*), menú o barra lateral (*sidebar*), contenido principal (*main*), panel lateral (*aside*) y pie (*footer*) | Encabezado con el menú (`NavMenu`), contenido y pie. No hay barra lateral |
| **Contenedor** | La caja que limita el **ancho máximo** del contenido y lo centra | `max-width: 1100px` |
| **Márgenes de página** | El espacio entre el borde de la pantalla y el contenido, a los lados | Los del `container` de Bootstrap: medio canal (0,75 rem) a cada lado |
| **Rejilla** (*grid*) | Las **columnas** en que se divide el contenedor, y el **canal** (*gutter*) entre ellas | La de Bootstrap: 12 columnas, canal de 1,5 rem |
| **Puntos de quiebre** (*breakpoints*) | Los anchos de pantalla en que la distribución cambia: celular, tableta, computador, pantalla ancha | Los de Bootstrap: 576, 768, 992, 1200 y 1400 px |
| **Espaciado** | La **escala** de distancias permitidas: entre bloques (*margin*) y dentro de cada uno (*padding*) | **No hay escala declarada:** `app.css` trae valores sueltos (0,25 · 0,4375 · 0,625 · 0,75 · 1 · 1,25 · 1,5 · 1,75 · 2,5 rem) |
| **Bordes** | Grosor, color y radio de las esquinas; y los separadores | `--bs-border-width`, `--bs-border-color`, `--bs-border-radius` |
| **Elevación** | Las sombras que dicen qué está «encima» de qué | — |
| **Densidad** | Si la interfaz es compacta, normal o amplia | Normal |
| **Capas** (*z-index*) | Qué tapa a qué: menú, ventanas modales, avisos | Las de Bootstrap |

### Qué decide un manual sobre la distribución

| Decisión | Qué resuelve | Si falta |
|---|---|---|
| **Regiones y su orden** | Dónde está el menú, qué va en el pie | Cada pantalla pone el menú donde le cabe |
| **Ancho máximo del contenido** | Que una línea de texto no cruce una pantalla de 27 pulgadas | Párrafos de 200 caracteres que nadie lee |
| **Márgenes y rejilla por punto de quiebre** | Cómo se ve en celular y en computador | Una versión de escritorio encogida |
| **Escala de espaciado** | Que los espacios sean pocos y repetidos | Cuarenta distancias distintas, todas «a ojo» |
| **Bordes y radios** | Que las tarjetas, botones y campos parezcan de la misma familia | Unos cuadrados, otros redondos, otros píldora |
| **Encabezado y pie: fijos o no, alto, fondo** | Que se reconozca la institución en cualquier pantalla | Un encabezado distinto por módulo |

> **El ancho del texto tiene una regla vieja y sigue vigente:** una línea
> cómoda tiene entre **45 y 75 caracteres**, con 66 como ideal (Bringhurst).
> Por eso el contenedor se limita: en este proyecto, a 1.100 px.

### Hay que medirla, como el contraste

La distribución también tiene criterios de accesibilidad, y se pueden comprobar
igual que el 4,5:1:

| Criterio WCAG 2.2 | Qué exige | Qué toca de la distribución |
|---|---|---|
| **1.4.10 Reflujo** (AA) | Que todo se pueda usar con **320 px de ancho** sin desplazarse a los lados | Los márgenes, la rejilla y los puntos de quiebre |
| **1.4.12 Espaciado del texto** (AA) | Que nada se rompa si el usuario aumenta el interlineado a 1,5 y el espacio entre párrafos al doble | Las alturas fijas: una caja de alto fijo corta el texto |
| **2.5.8 Tamaño del objetivo** (AA, nuevo en 2.2) | Botones y enlaces de **al menos 24 × 24 px**, o con espacio suficiente alrededor | El *padding* de botones y la separación entre ellos |
| **2.4.11 Foco no tapado** (AA, nuevo en 2.2) | Que lo que tiene el foco del teclado **no quede oculto** detrás de otra cosa | **Un encabezado fijo** (`sticky-top`) puede tapar el campo al que se llegó con Tab |

> **El último afecta a este proyecto:** el menú está fijo arriba
> (`sticky-top`). Si una página baja con Tab y el campo enfocado queda detrás
> del menú, se incumple el 2.4.11. Se arregla con
> `scroll-padding-top` igual al alto del menú, no quitando el menú fijo.

### En pantallas pequeñas: diseño adaptable

Cómo se ve la página en un celular **también es una decisión del manual**. Si
nadie la toma, la toma el navegador, que encoge la versión de escritorio hasta
volverla ilegible.

| Término | Qué es |
|---|---|
| **Diseño adaptable** (*responsive web design*) | Una sola página que **se reacomoda** según el ancho de la pantalla: rejilla fluida, imágenes que se encogen y reglas `@media` por punto de quiebre. Lo propuso Ethan Marcotte en 2010 |
| **Primero el celular** (*mobile first*) | Diseñar **primero la pantalla pequeña** y agregar a medida que crece, con `@media (min-width: …)`. Lo propuso Luke Wroblewski. Obliga a decidir qué es lo esencial |
| **Escritorio primero** (*desktop first*) | Lo contrario: diseñar para el computador y **quitar** cuando la pantalla se achica, con `@media (max-width: …)` |
| **Diseño adaptativo** (*adaptive*) | Varias distribuciones **fijas**, una por tamaño, en lugar de una que fluye. Se confunde con el adaptable, pero no es lo mismo |
| **Consultas de contenedor** (*container queries*) | Que **cada componente** se acomode al espacio de **su caja**, no al de la pantalla. Una tarjeta se ve igual en el menú lateral de un computador y en el ancho completo de un celular |
| **Ventana gráfica** (*viewport*) | El área visible del navegador. Sin `<meta name="viewport" content="width=device-width, initial-scale=1">`, el celular finge ser un computador de 980 px y encoge todo |

**Qué decide el manual para la pantalla pequeña:**

| Decisión | Ejemplo |
|---|---|
| **Qué versión del logo** | En el celular, a menudo el **isotipo solo** o el logosímbolo horizontal pequeño. Por eso el manual define las versiones (§3) y el tamaño mínimo |
| **Qué pasa con el menú** | Se pliega en un botón (☰), pasa a una barra inferior o a un cajón lateral |
| **Qué pasa con la barra lateral** | Se esconde en un cajón o baja después del contenido |
| **Qué pasa con las tablas** | Desplazamiento **dentro** de la tabla, no de toda la página; o cada fila se vuelve una tarjeta |
| **Márgenes y espaciado** | Más estrechos que en el computador, pero nunca cero |
| **Tamaño de los objetivos táctiles** | WCAG 2.2 exige **24 × 24 px** como mínimo (2.5.8). Apple recomienda **44 × 44 pt** y Android **48 × 48 dp**: el dedo es menos preciso que el ratón |
| **Tamaño de la letra** | No bajar el cuerpo de texto de 16 px; en los campos, menos de 16 px hace que el iPhone acerque la página al escribir |
| **Lo que no se puede depender del ratón** | Nada que solo aparezca al pasar el puntero (*hover*): en el celular no hay puntero |
| **Orientación** | Que funcione en vertical y en horizontal. WCAG 2.2 lo exige (1.3.4), salvo que una orientación sea esencial |

> **Cómo está este proyecto:**
> - Tiene la ventana gráfica bien declarada en `App.razor`.
> - El menú se pliega en un botón por debajo de 992 px (`navbar-expand-lg`).
> - `app.css` es **escritorio primero**: sus reglas para el teléfono son
>   `@media (max-width: 575.98px)` y lo achican: títulos de 1,5 rem, tablas
>   de 0,875 rem y botones de acción en columna.
> - **11 páginas tienen tablas sin envoltura de desplazamiento**
>   (`table-responsive`): `Clientes.razor`, `Productos.razor`,
>   `Usuarios.razor` y otras ocho. En un celular, una tabla ancha hace que se
>   desplace toda la página y no solo la tabla. El criterio 1.4.10 permite el
>   desplazamiento en las tablas de datos, pero lo correcto es que ocurra
>   **dentro de la tabla**.
>
> **Se comprueba así:** en el navegador, abra las herramientas (F12), active
> la vista de dispositivo y ponga **320 px de ancho**. La página no puede
> obligar a desplazarse a los lados, salvo dentro de una tabla.

### Cómo se lleva al código

**La misma regla del §6:** los valores van en el archivo de la marca, y las
pantallas usan la variable.

```css
/* marca.css: lo que el manual fija (valores de ejemplo, salvo el ancho) */
:root {
  --ancho-contenido:   1100px;   /* el contenedor: ninguna línea de texto más ancha */
  --margen-pagina:     1rem;     /* a los lados, en celular */
  --espacio-1: .25rem;  --espacio-2: .5rem;  --espacio-3: 1rem;
  --espacio-4: 1.5rem;  --espacio-5: 3rem;   /* la escala: no hay otros */
  --radio:             .375rem;  /* campos y botones */
  --radio-tarjeta:     .5rem;
  --alto-encabezado:   3.5rem;   /* también lo usa scroll-padding-top */
}

/* app.css: cómo se usa */
.contenido { max-width: var(--ancho-contenido); margin-inline: auto; }
html       { scroll-padding-top: var(--alto-encabezado); }
```

> **Y aquí pasa lo mismo que con los colores.** El ancho de 1.100 px está
> escrito **dos veces a mano** en
> [`MainLayout.razor`](../../front_blazor/Components/Layout/MainLayout.razor),
> una en el contenido y otra en el pie, con `style="max-width: 1100px;"`. Hoy
> coinciden. El día que alguien cambie una y olvide la otra, el pie y el
> contenido dejan de alinearse, y nadie sabrá cuál de las dos era la buena.
> **Es la misma lección del foco duplicado: una decisión, un lugar.**

### Lo que un manual derivado puede y no puede decir aquí

Siguiendo el §5:
- **Sí se puede medir** la distribución de las piezas oficiales: el ancho del
  sitio web, sus márgenes y el alto de su encabezado. Se anotan como
  **observación**, con la fuente.
- **No se puede inventar** una retícula «institucional» que nadie aprobó. Si
  la organización no la definió, el manual derivado dice **«no consta»** y
  declara la que usa el sistema como decisión técnica, no de marca.

### Cómo lo resuelven los sistemas de diseño conocidos

No hace falta inventar la rejilla: casi todos coinciden en el método.

| Sistema | Puntos de quiebre | Columnas y canal | Márgenes |
|---|---|---|---|
| **Material Design 3** (Google) | Clases de tamaño de ventana: compacta < 600, mediana 600–839, expandida 840–1199, grande 1200–1599, extragrande ≥ 1600 dp | Paneles en lugar de columnas; separación de 24 dp entre paneles | 16 dp en compacta, 24 dp desde mediana |
| **Carbon** (IBM) | 320, 672, 1056, 1312 y 1584 px | 4, 8 y 16 columnas; canal de 32 px | Medio canal a cada lado |
| **GOV.UK** (gobierno británico) | Celular, tableta y escritorio | Fracciones (mitad, tercio, dos tercios) | 15 px en celular, 30 px desde tableta; contenedor de 960 px |
| **Bootstrap 5** (el de este proyecto) | 576, 768, 992, 1200 y 1400 px | 12 columnas; canal de 1,5 rem | Contenedores de 540 a 1320 px |

**Every Layout** (Pickering y Bell) propone otro camino que conviene conocer:
pocas piezas que se acomodan solas (pila, barra lateral, centro, racimo) en
lugar de muchos puntos de quiebre. **Utopia** hace lo mismo con el espaciado:
una escala fluida con `clamp()` que crece con la pantalla en vez de saltar.

---

## 8. Cómo se comprueba en este proyecto

> **Aquí el manual no es un PDF aparte: son dos documentos que se leen juntos.**
> [`MANUAL_DE_MARCA.md`](../dominio/MANUAL_DE_MARCA.md) explica **qué** y **por
> qué**; [`marca.css`](../../front_blazor/wwwroot/marca.css) lo hace **exigible**,
> porque un color que no esté ahí **sencillamente no existe** para las pantallas.

**Y la ventaja de tenerlo en CSS en vez de en un PDF es que se puede CONTAR.**
«La interfaz se ve bien» no se califica; **«hay cero colores fuera de la paleta»
sí**:

```powershell
# 1 · NINGÚN color de marca escrito a mano fuera de marca.css.
#     OJO: hay DOS formas de escribir un color, y la segunda es la que se
#     escapa. Las sombras en rgba(0,0,0,…) NO cuentan: el negro de una sombra
#     no es un color de marca.
Select-String -Path front_blazor\wwwroot\app.css `
  -Pattern '#[0-9a-fA-F]{6}|rgba?\([0-9]' |
  Where-Object { $_.Line -notmatch 'rgba\(0, ?0, ?0|rgba\(255|/\*|^\s*\*' }

# 2 · TODOS los focos del mismo color: compare el valor de cada uno.
Select-String -Path front_blazor\wwwroot\*.css -Pattern ':focus' -Context 0,3

# 3 · El ámbar NO lleva texto encima. Revise a ojo dónde se usa:
Select-String -Path front_blazor\wwwroot\*.css `
  -Pattern 'ambar-cosecha|227, ?155, ?45'
```

> **El `rgba?` del comando 1 no es un adorno, y este proyecto lo aprendió a
> golpes.** Buscando solo `#rrggbb` el repositorio daba **cero colores a mano**
> — y tenía dos, escritos en el otro formato:
>
> | Dónde | Qué era |
> |---|---|
> | `app.css`, el foco del botón | `rgba(13, 110, 253, .25)` — **el azul de Bootstrap**, `#0d6efd` |
> | `marca.css`, el foco del campo | el borde en azul y **la sombra todavía en ámbar** |
>
> El segundo es el peor: una corrección anterior cambió el borde y **se olvidó
> de la sombra**, así que el foco quedó medio azul y medio ámbar. **Nadie lo
> notó, porque la comprobación no lo buscaba.**
>
> **Una comprobación que no puede fallar no está comprobando nada.**

| Qué se comprueba | Cómo |
|---|---|
| Los colores viven **solo** en `marca.css` | el comando 1 da **0** |
| Las pantallas usan variables, no valores | `app.css` usa `var(--…)`, nunca el hex |
| **Un solo** estilo de foco | el comando 2 lo encuentra una vez |
| El ancho del contenido vive en **un solo** lugar | `1100px` aparece una vez, en `marca.css` — hoy aparece **dos** veces en `MainLayout.razor` (§7) |
| Se usa en **320 px** sin desplazarse a los lados | vista de dispositivo del navegador a 320 px; solo las tablas pueden desplazarse, y por dentro (§7) |
| El ámbar nunca lleva texto | 2,09 no alcanza ningún umbral — §4 |
| El verde no se usa para texto pequeño sobre el fondo | 4,46 se queda a cuatro centésimas |
| El rojo significa **una** cosa: algo falló o se deshizo | No se usa para «destacar» un dato importante |

> **La última fila es la que más se rompe.** Usar el rojo para resaltar un dato
> que no es un error le quita el significado — y el día que haya un error de
> verdad, nadie lo va a distinguir.

Lo que **no** se comprueba es el gusto. No se trata de que la pantalla sea
bonita: se trata de que **cumpla un documento**, y de que cualquiera pueda
verificar que lo cumple **sin discutir de estética**.

---

## 9. Referencias

### Científicas

**Las normas, que aquí son la fuente autoritativa**

1. **W3C** — ***Web Content Accessibility Guidelines (WCAG) 2.2***,
   Recomendación del **12 de diciembre de 2024**. De ahí salen el **4,5:1**
   para texto normal y el **3:1** para texto grande y elementos no textuales,
   y la fórmula de luminancia relativa de la sección 4.
2. **ISO/IEC 25010:2023** — *SQuaRE, Product quality model*. **Citar el año**:
   en la revisión de 2023 la *usabilidad* pasó a llamarse **capacidad de
   interacción**, y la accesibilidad es una de sus subcaracterísticas. Casi
   todo lo que hay en internet describe la versión de 2011.

**La medición a gran escala, y por qué esto no es un detalle**

3. **WebAIM** — *The WebAIM Million*, informe **2026** sobre el millón de
   páginas de inicio más visitadas: el **texto de bajo contraste aparece en el
   83,9 %** de ellas —frente al 79,1 % en 2025—, con **34 instancias distintas
   por página en promedio**. Es **el fallo de accesibilidad más común de la
   web**, y va empeorando.
   → Por eso en este proyecto el contraste **se calcula** en vez de mirarse:
   cuatro de cada cinco sitios profesionales lo tienen mal y nadie se da
   cuenta a ojo.

**Actualizadas (2025-2026)**

4. «Perceptually-Minimal Color Optimization for Web Accessibility: A
   Multi-Phase Constrained Approach». arXiv **`2512.05067`** — cómo corregir
   el contraste **moviendo el color lo menos posible**, que es justo el
   problema cuando el color es de marca y no se puede cambiar.
5. «Context-Adaptive Color Optimization for Web Accessibility».
   arXiv **`2512.07623`**.
6. «A feasibility study on filtering low-accessibility web pages considering
   color vision deficiency». arXiv **`2606.22095`** — **el límite de las
   herramientas automáticas**: pasar el 4,5:1 no garantiza que lo vea alguien
   con deficiencia de visión del color.

> **Comprobadas en línea el 14 de septiembre de 2026.** Las que llevan DOI se pueden abrir por el DOI; las de arXiv, por su identificador.

### De gurús, blogs y fuentes primarias


1. **WCAG 2.2** — *Web Content Accessibility Guidelines 2.2*, recomendación
   del W3C; versión vigente del 12 de diciembre de 2024. Criterios 1.4.1 (uso del color),
   1.4.3 (contraste mínimo) y 1.4.11 (contraste de elementos no textuales) —
   `https://www.w3.org/TR/WCAG22/`
2. **Cómo se calcula la razón de contraste** — definición de luminancia
   relativa y de la fórmula, en el propio glosario de las WCAG —
   `https://www.w3.org/WAI/WCAG22/Understanding/contrast-minimum`
3. **Wheeler, Alina y Meyerson, Rob.** *Designing Brand Identity: A
   Comprehensive Guide to the World of Brands and Branding.* 6.ª ed., Wiley,
   2024. ISBN 978-1-119-98481-8. — De aquí sale la estructura estándar de un
   manual y la distinción entre identidad e imagen —
   `https://www.wiley.com/en-us/9781119984825`
4. **Airey, David.** *Logo Design Love: A Guide to Creating Iconic Brand
   Marks.* 3.ª ed., New Riders, 2026. ISBN 978-0-13-547675-8. — Versiones del
   logo, tamaño mínimo y usos incorrectos.
5. **Google Fonts** — de donde se obtienen Merriweather, Inter y Lato, las
   familias secundarias autorizadas por el manual de este proyecto —
   `https://fonts.google.com/`
6. **ISO 9241-112:2017**, *Ergonomics of human-system interaction — Part
   112: Principles for the presentation of information.* — Norma vigente
   sobre presentación de la información, incluida la codificación por color
   — `https://www.iso.org/standard/64840.html`
7. En este repositorio: [`marca.css`](../../front_blazor/wwwroot/marca.css) y el
   archivo `marca.css` del front.
8. **Bringhurst, Robert.** *The Elements of Typographic Style.* Versión 4.0,
   Hartley & Marks, 2012. — El largo de línea de 45 a 75 caracteres, con 66
   como ideal (§2.1.2).
9. **Müller-Brockmann, Josef.** *Grid Systems in Graphic Design.* Niggli,
   1981. — El origen de la retícula como decisión de identidad, no de
   diagramación suelta.
10. **WCAG 2.2, criterios de distribución:** 1.4.10 Reflujo, 1.4.12
    Espaciado del texto, 2.4.11 Foco no tapado y 2.5.8 Tamaño del objetivo —
    `https://www.w3.org/TR/WCAG22/`
11. **Material Design 3** — *Applying layout* (clases de tamaño de ventana) —
    `https://m3.material.io/foundations/layout/applying-layout`
12. **IBM Carbon** — *2x Grid* —
    `https://carbondesignsystem.com/elements/2x-grid/overview/`
13. **GOV.UK Design System** — *Layout* —
    `https://design-system.service.gov.uk/styles/layout/`
14. **Bootstrap 5** — *Breakpoints* y *Gutters* —
    `https://getbootstrap.com/docs/5.3/layout/breakpoints/`
15. **Pickering, Heydon y Bell, Andy.** *Every Layout.* —
    `https://every-layout.dev/`
16. **Utopia** — escalas fluidas de tipografía y espaciado —
    `https://utopia.fyi/`
17. **Marcotte, Ethan.** «Responsive Web Design». *A List Apart*, 25 de
    mayo de 2010. — El artículo que da nombre al diseño adaptable —
    `https://alistapart.com/article/responsive-web-design/`
18. **Wroblewski, Luke.** *Mobile First.* A Book Apart, 2011. —
    `https://abookapart.com/products/mobile-first`
19. **MDN** — *Container queries* (consultas de contenedor) y *Viewport meta
    tag* —
    `https://developer.mozilla.org/es/docs/Web/CSS/CSS_containment/Container_queries`
    y `https://developer.mozilla.org/en-US/docs/Web/HTML/Viewport_meta_tag`
20. **WCAG 2.2, entender los criterios 1.4.10 Reflujo y 1.3.4 Orientación** —
    `https://www.w3.org/WAI/WCAG22/Understanding/reflow.html` y
    `https://www.w3.org/WAI/WCAG22/Understanding/orientation.html`
21. **Apple** — *Human Interface Guidelines: Accessibility* (objetivos de
    44 × 44 pt) —
    `https://developer.apple.com/design/human-interface-guidelines/accessibility`
22. **Android Developers** — *Make apps more accessible* (objetivos de
    48 × 48 dp) —
    `https://developer.android.com/guide/topics/ui/accessibility/apps`

> Las normas ISO son de pago, pero su alcance y su índice se consultan gratis
> en el enlace. Las WCAG son públicas y gratuitas, y están traducidas.
