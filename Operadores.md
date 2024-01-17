## ¿Qué es?
Es una función que se encarga de transformar, combinar o manejar streams de datos o eventos de manera declarativa y composicional.

## Características 

* Permiten la manipulación de secuencias de datos asíncronas (streams) de manera abstracta.
* Encapsulan funciones reutilizables de transformación de datos.
* Se pueden combinar fácilmente unos con otros formando pipelines reactivos.
* Son en su mayoría funciones puras sin efectos secundarios.

## Se pueden clasificar en varias categorías según su función, por ejemplo:

peradores de Transformación: Estos operadores transforman los eventos emitidos por un observable. Ejemplos incluyen map (transforma cada evento a otro valor), filter (filtra eventos basándose en una condición) y mergeMap (transforma cada evento a un nuevo observable y luego los combina en un solo flujo).

* **Operadores de Combinación:** 

Permiten combinar múltiples flujos de eventos en uno solo. Ejemplos incluyen merge (combina eventos de varios observables en un solo flujo), concat (combina eventos en secuencia) y zip (combina eventos emparejados de varios observables).

* **Operadores de Creación:** 

Facilitan la creación de observables a partir de otras fuentes de datos. Ejemplos incluyen of (crea un observable a partir de valores dados), from (crea un observable a partir de una serie de eventos, como un array), y interval (crea un observable que emite eventos en intervalos regulares).

* **Operadores de Filtrado:** 

Permiten seleccionar eventos específicos de un flujo de eventos. Ejemplos incluyen take (limita la cantidad de eventos emitidos), distinct (emite eventos únicos) y debounceTime (ignora eventos cercanos en el tiempo, emitiendo solo el último).