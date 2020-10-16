
![enter image description here](https://www.tec.ac.cr/sites/default/files/media/branding/logo-tec.png)

**Instituto Tecnológico de Costa Rica**.

**Área de Ingeniería en Computadores.**

**Lenguajes Intérpretes y Compiladores.**

**Profesor:  Marco Rivera.**

**Grupo 02.**

**Tarea 2: RestauranTEC.**

![restaurantec](https://user-images.githubusercontent.com/38998436/96320590-08316080-0fd0-11eb-9007-22d7b5d4f8dc.png)



# Documentación.
Los sistemas expertos (SE) son aplicaciones de cómputo que involucran experiencia no algorítmica, para resolver cierto tipo de problema. Por ejemplo, los sistemas expertos se usan para el diagnóstico al servicio de humanos y máquinas. Existen SE que juegan ajedrez, que plantean
decisiones financieras, que configuran computadoras, que supervisan sistemas de tiempo real, que deciden políticas de seguros, y llevan a cabo demás tareas que requieren de experiencia humana.

### Objetivo General
- Desarrollar una aplicación que permita reafirmar el conocimiento del paradigma de
programación lógico.

### Objetivos Específicos
- Crear una aplicación que se comporte como un Experto utilizando Prolog.
- Aplicar los conceptos de programación lógico.
- Crear y manipular listas como estructuras de datos.

A continuación se presenta la documentación externa del proyecto RestauranTEC que se puede encontrar en [GitHub](https://github.com/Chago0900/RestauranTEC). El esquema del documento es el siguiente:
- 1 - Documentación del código.
  - 1.1 - Descripción de los hechos y reglas implementadas.
    - 1.1.1 - Hechos.
    - 1.1.2 - Reglas. 
  - 1.2 - Descripción de las estructuras de datos desarrolladas.
  - 1.3 - Descripción detallada del algoritmo general de solución.
  - 1.4 - Problemas sin solución.
  - 1.5 - Plan de Actividades.
  - 1.6 - Problemas solucionados.
  - 1.7 - Conclusiones y Recomendaciones del proyecto.
 - 2 - Bitácoras.
   - 2.1 - Bitácora de reuniones.
   - 2.2 - Bitácora de Santiago.
   - 2.3 - Bitácora de Tomás. 
 - 3 - Referencias.

## 1.1 - Descripción de los hechos y reglas implementadas.

### 1.1.1 - Hechos.

####  :floppy_disk: `restaurante([])`
**Descripción:** almacena la información de un restaurante individual.

**Parámetros:** recibe una lista con todos la siguiente información:
- Nombre.
- Estilo.
- Menú.
- Ubicación.
- Dirección exacta.
- Capacidad.
- Disposiciones.

**Ejemplo:**
```prolog
restaurante(["Bella Italia",
			 "italiano",
			 ["Pizza", ["Jamon y queso", "Suprema", "Hawaina"], "Calzone", [], "Espaguetti", []],
			 ["vino", "Fanta"],
			 ["San Pedro", "300m Sur de la entrada principal de la Universidad de Costa Rica"],
			 10]).
```

#### :floppy_disk: `tipoValor(valor, tipo, pregunta)`
**Descripción:** asocia los valores de la base de datos de restaurantes a un tipo y una pregunta para responder en la interfaz.

**Parámetros:** 
- valor: string de la base de datos.
- tipo: indica el tipo de valor que representa.
- pregunta: respuesta del sistema experta para el usuario de modo que la conversación continúe.

**Ejemplo:**
```prolog
tipoValor("italiano", estilo, "¿Algún plato en particular?").
tipoValor("Comida Rápida", estilo, "¿Algún plato en particular?").
```



### 1.1.2- Reglas.

#### :floppy_disk: `frase_usuario(X, N)`
**Descripción:** recibe la oración que redacta el usuario y la analiza para encontrar coincidencias con la base de datos.

**Parámetros:** 
- X: lista de palabras generada a partir de la oración que digita el usuario.
- N: variable que almacena una lista con las palabras que tienen coincidencia en la base de datos.

**Ejemplo:**
```prolog
frase_usuario(["quiero","comer","italiano"], N).
N = "italiano" .
```

#### :floppy_disk: `restauranTEC`
**Descripción:** representa el main del programa. Se encarga de generar la conversación y ser un mediador entre el usuario y la lógica.

**Parámetros:** ninguno.

**Ejemplo:**

## 1.2 - Descripción de las estructuras de datos desarrolladas.
La información de cada restaurante se encuentra en listas. Esto debido a que consideramos que sería más sencillo manejar la base de datos de esta manera, se recorre la lista sin necesidad de recorrer de recorrer otras listas dentro de la principal. 
Además, la oración de entrada del usuario también se divide en palabra por palabra, como elementos de una lista. Al igual que los restaurantes, el manejo de las palabras de entrada resulta más sencillo de manejar y recorrer.
Por lo tanto, cada vez que se requiere de un dato de los restaurantes entonces se recorre la lista  para obtenerlo.
## 1.3 - Descripción detallada del algoritmo general de solución.
El algoritmo es bastante sencillo.

En la base de datos no pueden haber más de dos coincidencias de restaurantes respecto a un dato por lo que el SE sólo hará dos preguntas máximo.
La idea consiste en revisar en cada respuesta del usuario las palabras que se encuentran en la base de datos de la aplicación, cuando se encuentra la palabra, se llama a una función que se encraga de contar la cantidad de veces que se repite la palabra, o viéndolo de otra forma, si ese valor se encuentra en varios restaurantes, si lo anterior es verdadero, el algoritmo lanzará otra pregunta, con la intención de encontrar una palabra que, se encuentre en la base de datos, y ademàs, que solamente un restaurante posea ese valor. Al encontrar el valor que solamente solamente se encuentra en un restaurante de la base de datos, se asegura que la única opción, según las escogencias del usuario, sea el restaurante que se caracteriza por este valor.

En caso de que la primera vez encuentre solamente una coincidencia entonces no avanzará a la siguiente pregunta.

## 1.4 - Problemas sin solución.
La siguiente función tenía como objetivo recibir la oración del usuario, encontrar si existe alguna palabra que se encuentre en la base de datos de los restaurantes, y si se encontrara una, contar la cantidad de veces que se repite en la base de datos. El principal problema al implementar la función fue manejar los valores de la base de datos de los restaurantes.

repeticiones(X, L):-
    \+ (L = 0).
repeticiones (X, L) :-
    M = findall(Y, restaurante(Y), L),
    repeticiones_aux(X, 0, M),
repeticiones_aux([Head|Tail], L, M) :-
    identifier(Head, M, 0, Z),
    repeticiones()

## 1.5 - Plan de Actividades.
|  Tarea | Descripción  | Tiempo estimado| Encargado|
|--|--|--|--|
|Investigación introductoria  | Investigar sobre analisis de palabras clave en Prolog y sistemas expertos. | Uno o dos dias.| Ambos |
|Elaboración de la base de datos|Tomar los restaurantes de ejemplo  y montar una base de datos en Prolog.|2 h| Santiago
|Mejorar la base de datos|Agregar bebidas y ampliar la gama de restaurantes.|2h|Tomás
|Analisis de palabras clave|Escribir la lógica para el análisis de coincidencias entre una lista de palabras y la base de datos de restaurantes.|1 día| Santiago
|Interfaz |Montar una interfaz de diálogo entre el usuario y el SE en la consola de Prolog.| 1 día|Tomás
|Acople|Implementar la base de datos con la interfaz y crear una conversación fluida con el usuario|1 día|Santiago.
|Documentación|Escribir la documentación interna y externa del programa.|medio día| Tomás.

## 1.6 - Problemas solucionados.
## 1.7 - Conclusiones y Recomendaciones del proyecto.
### Recomendaciones

## 2 - Bitácoras.
### 2.1 - Bitácora de reuniones.
`7 de octubre.`
Nos reunimos para leer la tarea y planear. Decidimos investigar un poco por nuestra cuenta y repartir tareas la pŕoxima reunión.

`9 de octubre.`
No teníamos idea de cómo repartir ideas pero decidimos que Santiago trabajaría en el análisis de las entradas y palabras mientras que Tomás comenzaría a montar una pequeña interfaz.

`12 de octubre.`
Tenemos la base de datos. Agregamos algunos valores como bebidas y un par de restaurantes extra. Nos ha costado que la conversación sea dinámica y natural.

`14 de octubre.`
Estamos apurados. Aún nos falta mejorar la fluidez de la conversación y terminar el filtro para que retorne los restaurantes correctos. Sin mencionar la documentación :cold_sweat:.

### 2.2 - Bitácora de Santiago.

`8 de octubre.`
Se realizó la investigación para conocer más sobre los aspectos de un sistema experto. Lo importante es entender sobre el análisis sintáctico.

`11 de octubre.`
He construido una pequeña base de datos de restaurantes y he realizado pruebas con Prolog para conocer mejor cómo manejar listas. 

`14 de octubre.`
Hoy se culminó el proyecto. Realizamos la documentación.

### 2.3 - Bitácora de Tomás.
`7 de octubre.`
Prolog. Un lenguaje intereante, me recuerda  mucho matemática discreta. He investigado un poco pero todavía no entiendo cómo hacer el análisis de palabras clave.

`12 de octubre.`
Amplie la base de datos para agregar bebidas y otros restaurantes. También, junto a Santiago definimos un modelo de análisis palabra por tipo de valor que debemos implementar aún.

`14 de octubre.`
Hemos corrido bastante. Me siento estresado porque nos hace falta la documentación y mejorar la conversación del SE.

## 3 - Referencias.
- Chaudhry Talha, [Tutorial: Learn Prolog Language by Creating an Expert System](https://medium.com/analytics-vidhya/learn-prolog-language-by-creating-an-expert-system-d46a811c58e8).
- Documentación de [Prolog](https://www.swi-prolog.org/).
- Especificación de la tarea.
