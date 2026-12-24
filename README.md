# preboles.github.io

Préboles: Predictor de arreboles

<p align="center">
  <img src="https://raw.githubusercontent.com/nicomedinap/nicomedinap.github.io/refs/heads/master/imagenes/preboles.png" alt="Description" width="550" height="300" >
</p>

Préboles es un gestor de información meteorológica que estima, mediante un modelo físico semiempírico, qué tan favorables son las condiciones para un arrebol al amanecer o al atardecer, considerando el camino óptico de la luz desde el Sol hasta el observador.

Prueba un demo del **modelo Local** $P_{\rm local}$ en el siguiente link: [preboles.github.io](https://preboles.github.io){:target="_blank"}

Prueba el **modelo óptico** $P_{\rm óptico}$ pronto.

Si quieres saber más, la documentación sigue:

---

### Índice
1. **[Introducción](#0-introducción)**
   - [1.1 ¿Qué es el arrebol?](#01-qué-es-el-arrebol)
   - [1.2 Características de Préboles](#02-qué-calcula-el-modelo-y-qué-no)
   - [1.3 ¿Para qué podría servir?](#03-la-eterna-pregunta-para-qué-podría-servir)
2. **[Visualizador de datos](#1-visualizador-de-datos)**
   - [2.1 El perfil meteorológico](#11-los-datos-el-perfil-meteorológico)
   - [2.2 El Ranking de ciudades]
   - [2.3 Capas, topografía y curvatura](#14-capas-de-nubes-topografía-y-curvatura-de-la-tierra)
3. **[Modelo Local]**
3. **[Modelo óptico](#2-modelo-óptico)**
   - [3.1 Rayos: refracción y bloqueo](#21-los-rayos-refracción-y-bloqueo-por-el-terreno)
   - [3.2 Nubes y atmósfera](#22-lo-que-pierde-la-luz-en-el-camino-nubes-y-atmósfera)
   - [3.4 Suma angular](#24-sumar-sobre-los-ángulos-de-visión)
   - [3.5 Índice Q](#25-de-la-intensidad-al-índice-q)
   - [3.6 Color rojo](#26-mirando-el-color-rojo)
4. **[Clasificación](#3-clasificación)**
   - [4.1 Episodio Q(α)](#31-un-arrebol-es-un-episodio-qα)
   - [4.2 Local vs. óptico](#32-modelo-local-y-modelo-óptico-o-cómo-usar-la-diferencia-como-diagnóstico)
5. **[Oportunidad pedagógica]**(#5-Oportunidad)
   - [5.1 Escala de tiempo del fenómieno]()
   - [5.2 Visualizando la física]
   - [5.3 Las implicancias de las predicciones: pensamiento crítico]
---

# 1. Introducción

En la pandemia del 2020 aprendí a leer las nubes. Basta con tener tiempo e interés, la verdad. Cualquiera puede hacerlo. Y en ese episodio, tuve tiempo de sobra para mirar el cielo, y no tan lejos esta vez. Ayuda, sin embargo, estar en un lugar donde el clima sea propicio para la ocurrencia de este fenómeno físico: esa es la verdadera suerte. Ahí estaba yo entonces, en Valparaíso, encerrado por la pandemia. Luego de generar un interés genuino en la naturaleza, bastó un par de días para notar patrones en las nubes, y bastaron un par de meses para que las primeras predicciones empezaran a cumplirse de forma esporádica. 

Como muchas personas observadoras, jugamos a predecir el futuro en base a la experiencia: las nubes tienen diferentes alturas, son diferentes estados del mismo gas, se mueven a diferentes velocidades, reflejan o dispersan la luz de forma diferente, y por las mismas razones se colorean diferente ante la luz del ocaso. Éstos son indicadores claros de procesos físicos. 
Estos conocimientos naturales fueron utilizados, en ese entonces, para salir pasear, hacer fotografías o a tomar chela en la playa, las cuales eran mi preocupaciones de ese entonces. Pasaron varios años para darme cuenta que, si yo pude desarrollar un método para predecir con cierto éxito, claramente podría diseñar un sistema básico para que lo hiciera por mi, sin tener que estar en el lugar para hacer una predicción. 

Así nació Preboles: Predictor de arreboles. Más evidencia aún de que el ocio es fundamental para nuestras vidas.

### 1.1 ¿Qué es el arrebol?

El arrebol ocurre cuando una fracción de luz roja del sol interactúa con las nubes, coloreandolas de una paleta de colores cálidos. Cuando las nubes están pintadas, se dice que están *arreboladas*. La palabra arrebol proviene del latín rubor ("enrojecimiento" o "rojez") o rubeus ("rojizo"), a través de formas relacionadas con el enrojecimiento. En inglés, los conceptos pueden ser buscados como afterglow. La RAE (https://dle.rae.es/arrebol) lo define de la siguiente forma:

> Arrebol: De arrebolar. Color rojo, especialmente el de las nubes iluminadas por los rayos del sol o el del rostro.

<p align="center">
  <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/Preboles1.jpg" alt="Preboles 1" width="80%" >
</p>
<p align="center">
  <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/Preboles2.jpg" alt="Preboles 2" width="80%" >
</p>

Sin duda una definición que considera por completo el avistamiento de nubes rojas al atardecer. Pero en la práctica, el concepto de arrebol es usado para englobar un grupo de fenómenos ópticos-atmosféricos que ocurren en el amanecer o atardecer, como por ejemplo los rayos crepusculares. Para nuestros propósitos, el arrebol será la radiación percibida del sol, especialmente la luz roja, producto de la interacción de algún tipo de nube. Aún así, yo creo que esta definición es insuficiente o incompleta para poder hablar o describir el conjunto de fenómenos físicos que ocurren en el Arrebol, es necesario definir de mejor manera el concepto, recolectando y observando información de forma sistemática para su real caracterización. 

### 1.2 Características de Préboles

Préboles es una aplicación web que utiliza datos meteorológicos y, dadas unas coordenadas, realiza una estimación de la ocurrencia del arrebol según uno de los métodos disponibles. Está escrita en JavaScript, usa [Open-Meteo](https://open-meteo.com) como fuente de datos meteorológicos principal. SunCalc para la posición y la hora de salida y puesta del Sol. Entrega una estimación de ocurrencia para ciudades y observatorios de Chile, para el amanecer y el atardecer, con un ranking de ciudades, mapas de distribución de la probabilidad y otras propiedades útiles para la detección. 

Para describir el arrebol con un modelo probabilistico, primero hay que asumir que el fenómeno arrebol es binario, es decir, puede haber arrebol, o no haber arrebol. Para que exista un arrebol, hay ciertas variables atmosféricas que deben coincidir desde donde el observador contemplará el fenómeno, como por ejemplo la presencia o falta de algunas nubes o la visibilidad hacia la dirección del sol. Entonces, necesitamos un estadístico que pueda describir la probabilidad de ocurrencia (ocurre/no ocurre, verdadero/falso, 0/1, etc) de un fenómeno dada la información que tenemos sobre él. 

Siguiendo esta línea argumentativa, hay dos estimaciones, que responden a preguntas distintas:
 
- **Modelo local** $P_{\rm local}$: usa las condiciones sobre la cabeza del observador (nubosidad por capa, elevación solar, humedad, radiación, viento en altura). Todas las variables se interpolan al instante del arrebol, estimado para las nubes altas, cuando el angulo Solar $\alpha$ está a $-2^\circ$ de elevación. Es un modelo "experto", basado en datos y experiencia. Se basa en una suma logística de la información disponible. 
- **Modelo óptico** $Q_{\rm óptico}$: Extensión natural del modelo anterior, incluyendo física óptica y geometría. Sigue la luz desde el Sol hasta el observador, a través de la atmósfera y de las nubes que hay lejos, en la dirección del Sol. En términos simbólicos, podemos representar la ruta de la luz como

$$ 
\text{Sol}\longrightarrow\text{atmósfera}\longrightarrow \text{nube}\longrightarrow\text{atmósfera}\longrightarrow\text{observador} 
$$

El modelo estima **qué tan favorables** son las condiciones para el arrebol dadas las coordenadas geográficas. Préboles no estima una "probabilidad calibrada", para eso es necesario tener una base de datos con la que contrastar, pero esa es una de las líneas de desarrollo del proyecto. 

---

### 1.4 ¿Para qué podría servir?

El arrebol goza de cierta popularidad entre las multitudes. Existe gente interesada en él por motivos diversos, principalmente solo por la experiencia, como para captura audiovisual. Préboles ayuda en la detección del fenómeno, por ende ayuda en la logística: planificación de recursos, desplazamiento a un lugar de observación, etc.

También, Préboles posee valor pedagógico, dado que la gente ve aplicado el método científico ante un fenómeno tan cotidiano de la experiencia humana. Muchas personas no saben que el fenómeno tiene nombre, y la cara se les ilumina ante la predicción del color de las nubes. Ese es un momento que pocas veces es posible generar en ciencias físicas. Si ese momento es administrado correctamente, elementos de física, geometría, cálculo y análisis de datos pueden ser presentados como elementos constructores de la realidad. 

Finalmente, y no menos importante: es un fenómeno bonito e interesante. Hay valor científico en predecir y señalar cuándo ocurrirá algo hermoso, particularmente cuando hay luz involucrada; una forma transferencia tecnológica de la astrofísica a la observación de nubes. Chile tiene una geografía privilegiada para la ciencia, es necesario realizar esfuerzos en explorar las posibilidades, y así poder ser consientes que somos parte de algo más grande, a lo menos, dos veces al día; y que nacimos en un lugar realmente privilegiado del mundo.  

---
# 2. Gestión y visualización de datos metereológicos

Hasta el 2025, sin duda sabía la existencia de grades bases de datos metereológicos, pero no había ninguna configuración mental personal que requiriera de aquellos datos. Según Wikipedia, en 1950 se funda la Organización Metereológica mundial, y antes de eso, fue fundada la Organización Metereológica Internacional, fundada en 1873. Ya en aquellos tiempos se entendía la importancia de la cooperación científica para el entendimiento del clima. En más de 100 años, han existido avances importantísimos en la comprensión del clima, y eso también alimenta los *surveys* dedicados para la captura de datos. 

Más de 100 años de esfuerzo y cooperación científica han hecho emerger bases de datos abiertas, como **Open-meteo**, la principal fuente de información de Préboles. Por lo tanto, el desarrollo de la plataforma ha sido orientado a utilizar los datos extraído de Open-meteo, con el fin de construir representaciones visuales de la información obtenida, como también su análisis con el fin de predecir el Arrebol.

Principalmente, los datos que se obtienen caracterizan la distribución de nubes bajas, medias y altas, y sus propiedades físicas, tales como su altura, velocidad, el porcentaje de cobertura de nubes, dada la grilla de valores de Open meteo, la cual tiene una resolución espacial de 11x11 km. Entonces, es importante visualizar esta información de forma anema para su entendimiento.

## Reportes por ciudad 

Información por ciudad
<p align="center">
<table>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/Preboles_caracteristicas1.png" width="460"><br>
      <sub>Información disponible para caada ciudad. En este caso, Punta Arenas</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/Preboles_caracteristicas2.png" width="300"><br>
      <sub>Ranking de ciudades con mejores condiciones para la ocurrencia del arrebol al atardecer</sub>
    </td>
  </tr>
</table>
</p>



Serie de tiempo:
<p align="center">
  <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/Preboles_caracteristicas2.png" width="50%" >
</p>


### 2.2 El ranking de ciudades 

Cuando apareció el concepto de **Modelo Local**, fue preguntándome cuál sería la ciudad con más arreboles de Chile. 


<p align="center">
  <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/Preboles_caracteristicas2.png" width="50%" >
</p>




# 3 Modelos de predicción: el modelo local

En primera instancia y dada mi experiencia *local* prediciendo el arrebol, me daba cuenta que, dada la con distribución de nubes observadas con mis propios ojos, podía hacer una predicción que, muchas veces, funcionaba. Con eso en mente definí el **Modelo Local**, que considera que basta saber la información de las nubes sobre la cabeza del observador para realizar una estimación. Con el tiempo, me di cuenta que el modelo local estaba incompleto, y que era necesario tener en cuenta la distribución de las nubes hacia la dirección del sol, esto es lo que luego convertiré en el **Modelo óptico**. Para hablar sobre los modelos, primero debemos definir la unidad básica de préboles: el Perfil metereológico.  

### 3.1 El perfil metereológico

*Por simplicidad, siempre se hablará del arrebol de la tarde, pero el del amanecer se modela de la misma forma*

Si queremos predecir el arrebol en unas coordenadas geográficas (latitud, longuitud) = $(\phi, \lambda)$ dadas, consultamos a Open-Meteo la distribución de nubes a lo largo del día y calculamos la hora en que ocurrirá la puesta de Sol, como también la dirección en la que está proyectado. Luego consideramos un transecto en la dirección de la puesta de sol. Podemos entonces definir el **perfil meteorológico** P_i como un conjunto de puntos $i=1,\ldots,N$, donde cada punto es un arreglo de valores:

$$
P_i=(d_i,\phi_i,\lambda_i, z_i, C_i^{\rm BAJAS},C_i^{\rm MEDIAS},C_i^{\rm ALTAS},T_{{\rm ambiente},i},p_i,H_i,SW_i)
$$

donde la siguiente tabla describe cada uno de los componentes del Perfil metereoloógico:

| Símbolo | Significado | Unidad |
|---|---|---|
| $d_i$ | distancia desde el observador | Km |
| $\phi_i,\ \lambda_i$ | latitud y longitud | grados |
| $z_i$ | altura del terreno | km | 
| $C_i^{\rm BAJAS},\ C_i^{\rm MEDIAS},\ C_i^{\rm ALTAS}$ | cobertura de nubes bajas, medias y altas | % |
| $T_i^{\rm ambiente}$ | temperatura del aire | Celcius | 
| $p_i$ | presión | Bares |
| $H_i$ | humedad relativa | % |
| $SW_i$ | radiación de onda corta (o *Short wavelength*) | $\frac{W}{m^2}$ |

La distancia $d_i$ serán elegidas de tal forma que siempre sean equiespaciadas. Si los puntos están separados por un paso constante $\Delta s$, la distancia de cada uno es

$$
d_i=(i-1)\ \Delta s,\qquad i=1,\ldots,N
$$

donde se cumple que d_1 = (1-1)\Delta s = 0. Así, el primer punto $i=1$ corresponde a la posición del observador, por lo que $d_1=0$. El **modelo local** utiliza solo este punto, $P_1$, es decir, sólo utilizamos la información metereológica proyectada sobre el observador. 

Por otro lado, el **modelo óptico** utiliza toda la información y avanza desde el observador en la dirección del acimut solar $A$, considerando la distribución de datos en múltiples lugares geográficos.

### 3.2 El modelo local

El modelo local fue la primera idea de este proyecto, y [fue publicado como herramienta online](https://nicomedinap.github.io/2025/12/21/Preboles.html) en mi blog personal en Diciembre del 2025. Es un modelo basado en un "modelo experto" (una forma elegante de decir "al ojo"). es decir, en base a la  experiencia y datos. Trata de estimar la ocurrencia del arrebol dados los datos metereológicos locales, asumiendo que es posible sólo al considerar la metereología local. 

Como se ha mencionado, para que exista un arrebol, hay ciertas variables atmosféricas que deben coincidir desde donde el observador contemplará el fenómeno, como por ejemplo la presencia o falta de algunas nubes o la visibilidad hacia la dirección del sol.

Entonces, necesitamos un estadístico que pueda describir la probabilidad de ocurrencia (ocurre/no ocurre, verdadero/falso, 0/1, etc) de un fenómeno dada la información que tenemos sobre él. Esta es (casi) la definición de una regresión logística. Básicamente es una regresión normal (la suma ponderada de la información disponible), la unidad base de las redes neuronales clásicas. La regresión logística se define de la siguiente forma:

$$
\displaystyle p(\vec{x})={\frac {1}{1+e^{-f(\vec{x}) }}},
$$

donde la probabilidad es un numero real, y está contenida en el intervalo $0&lt;p(\vec{x})&lt;1$. La probabilidad depende del vector $\vec{x}=(x_1, x_2, \cdots, x_n)$, el cual contiene la información que hemos recolectado del arrebol, y $f(\vec{x})$ es una función lineal que depende de la información del fenómeno. Si definimos $f(\vec{x})$ de la forma:

$$
f(\vec{x})= \beta_{0}+\beta_{1}x_{1}+\beta_{2}x_{2}+\cdots +\beta_{n}x_{n} = \beta_{0} + \sum_{i=1}^n \beta_{i}x_{i},
$$

donde el set de valores $\beta_i =\{ \beta_0,\beta_1,...\beta_n \}$ es un arreglo de $n+1$ pesos o factores ponderantes del vecto de características $\vec{x}$. Considerando notación vectorial:

$$
\Rightarrow f(\vec{x})= \beta_{0} + \vec{\beta}\cdot \vec{x},
$$

es decir, si determinamos los $n+1$ parámetros o pesos $\vec{\beta}$, podremos obtener la contribución de cada factor climático (o características) $\vec{x}$ por las cuales ocurre un arrebol. Si tenemos todo lo anterior, una predicción podría ser realizada. Finalmente, nuestro modelo probabilistico es:

$$
\displaystyle p(\vec{x})=\frac{1}{1+\exp{ \left( -\left( \beta_{0} + \vec{\beta}\cdot \vec{x} \right) \right)}}.
$$

¿Cómo obtener el set de valores $\beta_i$? Éstos pueden ser obtenidos a través de métodos de ajustes estadísticos (como míminos cuadrados o métodos de máxima verosimilitud) si tenemos una base de datos con la qué consultar (spoiler alert: no había).

## 3.3 Cambio de paradigma: mirando hacia el Acimut

Sin datos, había que usar el modelo a ciegas: a veces funcionaba, a veces no. ¿El modelo realmente funcionaba o sólo estaba, por azar, reconociendo arreboles? ¿Cómo distinguir si realmente funciona? Había que construir una base de datos con la que consultar y poder avanzar: Los charlatanes se regocijan en sus aciertos y esconden sus fallas. 

Un día por la mañana, en el lugar donde vivía, Préboles anunciaba un 10% de prob. de arrebol, y afuera, hacia la cordillera, el cielo más hermoso que avistaba desde hace un tiempo. Ese día tenía que ir en dirección a la cordillera, entonces me fui todo el camino pensando por qué (mierda) Préboles no detectaba tal fenómeno, ya que tenía todo lo necesario (solo nubes altas). En un momento, me di cuenta que el arrebol se extendía hasta el horizonte, por detrás de una de las montañas locales más grandes (sobre los 3mil metros). Esas nubes estaban por lo menos a 50-100 km, sin duda estaban fuera de la casilla de 11x11 km de Open-meteo. En ese momento comprendí que ese arrebol no estaba ocurriendo en las nubes sobre mi cabeza, sino que en las nubes que estaban de camino al sol, hacia el **Acimut** solar.

Es posible avistar arreboles de nubes distantes si la configuración geométrica de las nubes lo permite; y de la misma forma, no será posible ver el arrebol, incluso en las mejores **condiciones locales** si es que hay nubes en dirección al acimut, y la luz es bloqueada o absorbida. 
Entonces, dado que los rayos del sol viajan en línea recta, como el buen vector que es, es posible recurrir a la física óptica para describir las interacción en el camino óptico que tienen los rayos del sol hasta un posible observador. Emergía un nuevo paradigma.

## 4 El Modelo óptico Q

Los rayos viajan desde el sol, atraviesan la atmósfera antes de llegar a las nubes, las nubes abserven, reflejan o dispersan la radiación solar, y llega hasta nuestros ojos, luego de atravesar nuevamente la atmósfera. Podemos representarlo de la siguiente forma:

$$ \text{Sol}\longrightarrow\text{atmósfera}\longrightarrow \text{nube}\longrightarrow\text{atmósfera}\longrightarrow\text{observador} $$

Así, cada concepto anterior puede ser modelado físicamente y así estimar la ocurrencia del arrebol dado el perfíl meteorológico $P_i$ en una serie de puntos equiespaciados en la dirección del acimut solar. El resultado se construye sumando las contribuciones de las celdas nubosas (una grilla de nubes) a lo largo de rayos de observación, para una elevación solar $\alpha$ dada. A ese estadístico lo llamo el **modelo óptico** $Q_{\rm óptico}$, y existe uno para cada valor de elevación solar $\alpha_i$ con respecto al observador.

Su ventaja principal frente al **modelo local** $P_{\rm local}$ es que incorpora la posición de las nubes en la dirección solar y la visibilidad entre las nubes y el observador.

### 4.1 El arrebol es un episodio

En astronomía, elevación solar = tiempo, así que contrastar calcular $Q(\alpha)$ es asumir que el arrebol no es un instante del día, sino un **episodio**, un intervalo o ventana de tiempo donde potencialmente puede ocurrir el fenómeno físico del arrebol. 
En un pequeño intervalo temporal $\Delta t$ el ángulo de elevación solar cambia un $\Delta \alpha$. Si en ese cambio, además, es observada una intensidad de luz $\Delta I$ de los rayos solares en una nube, es posible construir un estadístico dada la evolución temporal de la serie de tiempo Q(\alpha_i), y así indicar si se dieron las condiciones físicas para que ocurriera el arrebol o no.

### 4.2 Suposiciónes del modelo

Para poder construir la física y el proceso anterior, las siguiente suposiciones fueron tomadas en cuenta:

1. El problema es puede ser descrito de forma bidimensional. Se trabaja con un "corte vertical" a lo largo del acimut del Sol. Se supone que las nubes no cambian en la dirección transversal.
2. La cobertura nubosa es un medio parcialmente opaco, por lo tanto, es posible utilizar las leyes de Beer Lambert.
3. Una cobertura de 40% de nubes no se modela como "nubes sueltas" con huecos entre ellas, sino como una capa de espesor fijo que atenúa una fracción  $c_\kappa$ de la luz en cada celda atravesada.
4. La Tierra es una esfera de radio $R = 6371 km$, con una atmósfera exponencial.
5. La meteorología no cambia durante todo el episodio: se usa el mismo dato horario de Open-Meteo para todas las elevaciones solares.

Por lo tanto, consideramos una transmisión de radiación plano-paralela hacia las nubes, para llegar finalmente al observador, localizado en algún punto de Chile. El proceso físico del arrebol puede ser descrito en cinco etapas:

1. **Perfil geográfico y curvatura:** crear puntos a lo largo del acimut solar, con una separación espacial definida.
2. **Trazado de rayos:** propagar rayos solares y rayos de visión, con curvatura y refracción si están habilitadas.
3. **Transmisión e interacción:** estimar la atenuación atmosférica, la transmisión por nubes y la emisión efectiva de cada celda. ponderar la contribución con una función de fase según la capa y la geometría, y con un filtro de color que descarta la luz intensa pero poco roja.
4. **Contribuciones óptica:** sumar las contribuciones por rayo, hallar el máximo e integrar sobre ángulos.
5. **Indicador y predicción:** transformar la intensidad en un score, repetirlo para varias elevaciones solares y calcular estadísticos integrados.

Iremos punto por punto explicando el proceso, pero las matemáticas serán dejadas en otro lugar.

### 4.3 Perfíl geográfico y curvatura 

El acimut solar indica hacia qué sector del horizonte se pone o aparece el Sol. En vez de usar solo el dato del lugar del observador, camino hacia esa dirección y consulto la meteorología en cada punto del camino.

A partir de la posición inicial $(\phi_1,\lambda_1)$, el acimut $A$ y la distancia superficial $d$, el punto final sale de la geometría esférica. Como en geometría esférica, ir de un punto a otro equivale a definir un vector del origen a uno de esos puntos y rotarlo un angulo. Si se define ese ángulo central $\delta$:

$$ \delta=\frac{d}{R}. $$

La latitud final es

$$ \phi_2=\arcsin\left[ \sin\phi_1\cos\delta+ \cos\phi_1\sin\delta\cos A \right]. $$

La diferencia de longitud puede escribirse, en una forma estándar como

$$ 
\Delta\lambda=\rm{atan2} \left( \sin A\sin\delta\cos\phi_1, \ \cos\delta-\sin\phi_1\sin\phi_2 \right), 
$$

$$
\lambda_2=\lambda_1+\Delta\lambda
$$

Se construye un **transecto** en la dirección del acimut solar $A$ sobre la Tierra (una esfera de radio $R_\oplus=6371\ \mathrm{km}$). Se dan una serie de pasos $\Delta s$ hasta alcanzar una distancia de 150 $\mathrm{km}$. y en estos $i$ pasos se obtiene el perfil metereológico $P_i$. Cada entrada del perfil $P$ contiene distancia, latitud, longitud, elevación, nubosidad por capa y variables meteorológicas. 

El modelo utiliza tres capas, cada una con su propio régimen de dispersión y reflexión de la radiación incidente:

| Capa  | Base (km) | Techo (km) | `KAP` | `KAPEM` |
|-------|-----------|------------|-------|---------|
| Alta  | 7.0       | 7.5        | 0.05  | 0.35    |
| Media | 2.5       | 6.0        | 0.90  | 0.50    |
| Baja  | 0.4       | 2.0        | 0.97  | 0.90    |

Dada la curvatura del terreno, sin duda es necesario aplicar la corrección de la tierra esférica, pero también es necesario

La base se corrige según la altura del terreno:



$$z_{\mathrm{base},k}(i)=\max(LB0_k,z_{\mathrm{terreno}}(i)+0.3),$$
$$z_{\mathrm{techo},k}(i)=z_{\mathrm{base},k}(i)+(LB1_k-LB0_k).$$

A veces se usa la aproximación de caída del horizonte

$$ h_{\rm corr}(s)\simeq h-\frac{s^2}{2R}. $$

Es una aproximación de pequeña distancia, que sale de expandir la geometría esférica. Para distancias grandes, o para rayos que hay que seguir con precisión, es preferible trabajar directamente con la transformación esférica.


## 4.4 Trazado de rayos

En la aproximación de Sol lejano, los rayos solares que alcanzan la región son paralelos fuera de la atmósfera. Con la convención del documento, una posible dirección inicial de propagación en el plano del corte es

$$ \hat{\mathbf u}_0=(\cos\alpha,\sin\alpha). $$

Este rayo es, en realidad, una serie de rayos donde la inclinación de su dirección de propagación va cambiando con el tiempo, dada la geometría de la órbita. ¿Cuánto tiempo? depende de la posición, estación, etc.






**Transmitancia por nubes** (paso 7):

$$ \ln T_{\rm nube}= \sum_j\Delta N_j\ln(1-c_j\kappa_j), \qquad T_{\rm nube}=e^{\ln T_{\rm nube}}. $$

**Masa de aire efectiva** (paso 7):

$$ m=\frac{1}{H_{\rm air}}\int e^{-h/H_{\rm air}}\,ds. $$

**Separación espectral simplificada** (paso 7):

$$ T_R=T_c e^{-\tau_{650}m},\qquad T_B=T_c e^{-\tau_{450}m}. $$

## 4.3 Suma angular
**Emisión e interacción** (paso 8):

$$ E_L=c_L(1-e^{-\sigma_L\Delta s}),\qquad \sigma_L=-\frac{\ln(1-\kappa_{{\rm Em},L})}{T_{\rm corr}}. $$

**Filtro de color** (paso 8):

$$ \rho=\ln\frac{R}{B},\qquad g_L(\rho)=t^2(3-2t),\quad t=\min\left(1,\max\left(0,\frac{\rho-\rho_{0,L}}{\rho_{1,L}-\rho_{0,L}}\right)\right). $$

**Contribución de cada celda** (paso 8):

$$ \Delta I_L= B_LE_L\Phi_LT_{\rm view} \left[T_R^{\rm Sun}e^{-\tau_{650}m_{\rm view}} -T_B^{\rm Sun}e^{-\tau_{450}m_{\rm view}}\right] g_L\,T_{\rm below}. $$

## 4.4 Índice Q

Es un *score óptico normalizado*, acotado entre 0 y 1, que resume cuánta luz enrojecida llegaría al observador desde las nubes a lo largo de la dirección del Sol, según las aproximaciones de este documento.

Junto a $Q$ calculo una segunda curva, $Q_f$, con un **filtro de color** que solo deja contar la luz muy enrojecida (ver 8.4 y 10.3). La comparación entre las dos dice cuánto del arrebol es realmente rojo.

## 4.5 Color rojo


---

# 5. Clasificación

## Fuentes de información

En un principio, constaba sólo de mi observación a través de diferentes ciudades. Por cosas de la vida, me tocaba viajar por diferentes ciudades de Chile e iba registrando las fechas de las tardes en las que me encontraba con un arrebol. Con el paso del tiempo, empecé a considerar la observación de cámaras en vivo que emiten a lo largo de Chile, y con eso sistematizar la recolección de información.

Con la primera versión de préboles, que ahora yo llamo el **modelo local** considebara que el arrebol sólo dependía de las nubes que estaban diréctamente por sobre nuestras cabezas, las cuales, dada la grílla de Open-Meteo, era una superficie alrededor de 100 km al cuadrado (11x11 km). Para mi, esto era suficiente. 

Con los meses, fui monitoreando las predicciones en varias partes de Chile y con sorpresa veía que, muchas veces que yo decía que no habría (y el detector si) ocurría el arrebol. Como también, muchas veces terminaba mirando puestas de sol espectaculares, mientras el detector decía que la probabiliadad de ocurrencia tenía al 0%. Algo faltaba aún.

Como faltaba información, me puse a recolectar posibles fuentes de datos. Ya no bastaba la expeciencia: era muy lenta (con suerte 2 mediciones por día) y dependia de la observación y amabilidad de otras personas para obtener tales observaciones. Así fue como di con una serie de cámaras que emiten en directo en diferentes puntos de chile. De norte a sur: Mejillones, Observatorio ALMA, Vallenar, La Serena, Valparaíso, Santiago, San Fernando, Concepción, Puerto Williams, Punta Arenas. Estas serán las que se llamarán las "Cámaras en vivo", y serán la gran fuente de información de este proyecto. Por otro lado, también es posible consultar las cámaras de los diferente aerodromos en Chile, los cuales van publicando fotos en intervalos regulares de una hora. Por lo tanto, estas cámaras se usan más para "confirmar" que hubo un arrebol, más que para "desconfirmar" (es decir, es mucho más probable clasificar un atardecer con un 1, que con un 0). Esto puede introducir sesgos. 

IMAGEN DE CHILE CON LAS LOCALIZACION DE LAS CAMARAS

<p align="center">
  <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/chile_camaras_aerodromos.jpg" alt="Mapa de cámaras en Chile" width="220">
</p>

Dicho lo anterior, las fuentes de información de Préboles son:

1. **Observación directa**: Basada en la expertiz de la persona que reporta. También se considera en este grupo la obtención de una fotografía o archivos similares.
2. **Emisiones en vivo de cámaras públicas** (digamos): Diversas personas mantienen emisiones en vivo de lo que sucede en diferentes puntos del país. Se ha escrito y diseñado un sistema basado en bash script que graba, recolecta y analiza estas transmisiones.
3. **Cámaras de Aeródromos**: Al parecer, por normas aeronáuticas, en este tipo de lugares es necesario tener imágenes en vivo cada cierto tiempo, lo que lo hace una excelente fuente de información a lo largo de chile.   

Lamentáblemente no todo es bueno. Este sistema presenta debilidades estadísticas: los sesgos. Al ser el arrebol un fenómeno temporal, presenta por definición, variabilidad. Esto induce sesgos en los datos que son reportados. En principio, los sesgos tendrían que auto regularse al verse incrementada la muestra, pero es necesario tener en cuenta esto en las primeras etapas de este desarrollo. Es por esto que he creado la categoría de 0.5, dado que no estoy seguro si ocurrió o no. 

---

## Clasificación y creación de una guía de referencia para clasificación de imágenes del arrebol

Dado que el arrebol son ventanas en el día donde puede pasar dicho fenómeno, basta que el/la observador/a aviste **a lo menos una** coloración de nubes **suficiente**, con una intensidad dada, para considerar que hubo arrebol. 
Dicha la anterior premisa, es necesario considerar que el arrebol es un **fenómeno caótico**, porque su aparición no solo depende de las condiciones metereológicas locales, sino que también de la geometría que poseen las nubes de camino a la dirección del sol. Por lo tanto, se considerarán los casos "simples" como una guía sobre cómo poder clasificar el fenómeno. Las escalas son las siguientes:

| Etiqueta | Significado | Criterio de clasificación |
|---|---|---|
| **1** | Sí hubo arrebol | El observador avista al menos una nube con coloración suficiente e intensidad clara, en la ventana del amanecer o atardecer |
| **0.5** | Más o menos / dudoso | Hay indicios de coloración, pero no se está seguro de si constituye arrebol |
| **0** | No hubo arrebol | No se observa coloración suficiente en las nubes durante la ventana correspondiente |

---

### `ObservacionDirecta/`

Lo que sigue, son ejemplos donde YO CLASIFICO el arrebol en base a lo que yo considero la fenomenología asociada al arrebol. Sería interesante que alguien clasificara de otra forma, dadas las mismas reglas.

<table>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/LasCampanas_SI.jpg" width="220"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_5091.JPG" width="220"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_1777.JPG" width="220"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_20200829_231205_711.jpg" width="220"><br>
      <sub>Sí</sub>
    </td>
  </tr>

  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/05_1.JPG" width="220"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_4472.JPG" width="220"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_8879.JPG" width="220"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/20201005_195049.jpg" width="220"><br>
      <sub>Más o menos</sub>
    </td>
  </tr>

  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_0327.JPG" width="220"><br>
      <sub>No</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_0519.JPG" width="220"><br>
      <sub>No</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_1393_NO.JPG" width="220"><br>
      <sub>No</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/ObservacionDirecta/IMG_1509_No.JPG" width="220"><br>
      <sub>No</sub>
    </td>
  </tr>
</table>

> **Nota:** . 

---

### `CamarasEnVivo/`

| # | Ciudad | Canal Youtube|
|---|--------|-------|
| 1 | Rapa Nui | [@MarejadasUV](https://www.youtube.com/@MarejadasUV) |
| 2 | ALMA | [@astroasahi](https://www.youtube.com/@astroasahi) |
| 3 | Mejillones | [@MarejadasUV](https://www.youtube.com/@MarejadasUV) |
| 4 | Vallenar | [@envivoimvallenar](https://www.youtube.com/@envivoimvallenar) |
| 5 | La Serena | [@LaSerenaDrone](https://www.youtube.com/@LaSerenaDrone) |
| 6 | Valparaíso | [@Manupuntocl](https://www.youtube.com/@Manupuntocl) |
| 7 | Santiago | [@SCLSkylineLive](https://www.youtube.com/@SCLSkylineLive) |
| 8 | San Antonio | [@sanantonioimagen](https://www.youtube.com/@sanantonioimagen) |
| 9 | Puerto San Antonio | [@sanantonioimagen](https://www.youtube.com/@sanantonioimagen) |
| 10 | El Quisco | [@sanantonioimagen](https://www.youtube.com/@sanantonioimagen) |
| 11 | San Fernando | [@bombatercera](https://www.youtube.com/@bombatercera) |
| 12 | Pichilemu | [@MarejadasUV](https://www.youtube.com/@MarejadasUV) |
| 13 | Curicó | [@vlnradio](https://www.youtube.com/@vlnradio) |
| 14 | Concepción | [@concecam](https://www.youtube.com/@concecam) |
| 15 | Punta Arenas | [@ExploraAustralis](https://www.youtube.com/@ExploraAustralis) |
| 16 | Puerto Williams | [@marcelogr250](https://www.youtube.com/@marcelogr250) |


<table>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Valparaiso_si.jpg" width="320"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Pichilemu_28_07_2026.jpg" width="320"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Captura%20de%20pantalla%20de%202026-11-16%2007-36-36.png" width="320"><br>
      <sub>Sí</sub>
    </td>
  </tr>

  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Captura%20de%20pantalla%20de%202026-11-16%2007-34-59.png" width="320"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Quintero_masomenos.jpg" width="320"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/SanAntonioNo.jpg" width="320"><br>
      <sub>Más o menos</sub>
    </td>
  </tr>

  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Concepcion_28_09_2026_NO.jpg" width="320"><br>
      <sub>No</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/Mejillones_21_09_2026_NO.jpg" width="320"><br>
      <sub>No</sub>
    </td>
        <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasEnVivo/ALMA_28_09_2026_NO.jpg" width="320"><br>
      <sub>No</sub>
    </td>
  </tr>
</table>

---

### `CamarasDeAerodromos/`

https://aipchile.dgac.gob.cl/camara/

<table>
  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/APEX_si.jpg" width="320"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/Dalcahue_SI.jpg" width="320"><br>
      <sub>Sí</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/Si.jpg" width="320"><br>
      <sub>Sí</sub>
    </td>
  </tr>

  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/Palena_masomenos.jpg" width="320"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/masomens.jpg" width="320"><br>
      <sub>Más o menos</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/Rodelillos_masomenos.jpg" width="320"><br>
      <sub>Más o menos</sub>
    </td>
  </tr>
  

  <tr>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/SantoDomingo_no.jpg" width="320"><br>
      <sub>No</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/LaFlorida_no.jpg" width="320"><br>
      <sub>No</sub>
    </td>
    <td align="center">
      <img src="https://raw.githubusercontent.com/nicomedinap/preboles.github.io/refs/heads/main/Documentacion/Clasificacion/CamarasDeAeropuertos/AerodromoBalmaceda_niIdea.jpg" width="320"><br>
      <sub>No (?) </sub>
    </td>
  </tr>
</table>



## 5. Oportunidad pedagógica

En el contexto del enfoque pedagógico problematizado, el Arrebol se puede usar como un problema estructurante, es decir, es posible usar la observación cotidiana de las nubes para la enseñanza y discusión de las tres diferentes etapas del método científico: Que explique la evidencia, que sea una teoría falsable, y que realice predicciones testeables. 

Las herramientas usadas para construir Préboles son las mismas que cualquier estudiantes de ciencias básicas y son las que se enseñan en los primeros cursos, tales como vectores, calculo, geometría esférica. Y la gran ventaja es que, la escala temporal de los fenómenos físicos del arrebol es del orden de los minutos, por ende, al hacer una predicción, en realidad uno está **prediciendo el futuro**. Esto es muy llamativo para la gente, y dota de significado científico un concepto hurtado por la pseudo-ciencias. 

Dentro de una estructura curricular espiral, en el cual las mismas herramientas se ponen a prueba una y otra y otra vez, el enfoque problematizado favorece la transferencia y la consolidación del conocimiento científico, desde un plano abstracto, casi nétamente matemático, a estar esquematizado en una experiencia cotidiana: Los rayos de sol ahora son vectores, las nubes son superficies reflectivas y la tierra es curva. 

La observación es validada como conocimiento empírico. Decir “hubo arrebol” se vuelve evidencia de un fenómeno físico que tiene explicación (las nubes altas seguían iluminadas con luz muy enrojecida y el Sol bajo el horizonte). Cuando la clasificación de una persona no coincide con la de otra o el modelo, hay que defender la postura, y esa discrepancia puede llevar a nuevo conocimiento. Esto tiene valor porque la argumentación no es opcional en una educación orientada al pensamiento crítico.

El arrebol parte de algo que el estudiante ya vio, y la abstracción llega después, como respuesta a una pregunta que él mismo se hizo. Además ocurre todos los días, así que cada tarde es una nueva oportunidad para aplicar la ciencia y validar las observaciones.

---

## Resumen

