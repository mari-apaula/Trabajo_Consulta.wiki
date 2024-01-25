## Manifiesto Reactivo

### ¿Qué es?

Es un set de principios que definen la iniciativa de arquitectura de sistemas reactivos. La idea principal es desarrollar sistemas que enfaticen la responsividad y resiliencia para lidiar con escenarios modernos como cargas impredecibles, fallos en la red, seguridad, etc. Básicamente es una guía de principios para construir sistemas robustos, escalables y sobre todo responsivos.

### Principios

* **Responsivo:** El sistema responde en un tiempo razonable a las peticiones de los usuarios.
* **Resistente:** El sistema permanece responsive frente a fallos.
* **Elástico:** El sistema permanece responsive bajo variaciones de carga.
* **Orientado a mensajes:** Los componentes del sistema se comunican mediante mensajería asíncrona.


### Características 

* Altamente concurrentes y asíncronos
* Diseñados para falta de recursos
* Enfocados en tiempos de respuesta predictibles
* Escalamiento horizontal


### VENTAJAS 
* **Reactividad:** La programación reactiva se centra en la reactividad a los cambios. Esto significa que las aplicaciones pueden responder de manera eficiente a eventos y actualizaciones en tiempo real, proporcionando una experiencia de usuario más dinámica.
* **Flexibilidad:** El mensaje asíncrono facilita la evolución independiente de los componentes y servicios de un sistema reactivo.
* **Tolerancia a fallos:** La replicación, contención de fallos, supervisión y recuperación automática permiten a los sistemas reactivos mantener disponibilidad incluso durante interrupciones o fallos de componentes individuales.
* **Facilita la Prueba:** La estructura modular y la separación de las operaciones de manipulación de datos en operadores reactivos pueden facilitar las pruebas unitarias y la verificación del comportamiento de la aplicación en diferentes escenarios.


### DESVENTAJAS

* **Curva de Aprendizaje:** La adopción de la programación reactiva puede implicar una curva de aprendizaje significativa para los desarrolladores que no están familiarizados con los conceptos y patrones asociados. El cambio de paradigma puede requerir tiempo y esfuerzo para comprender completamente.
* **Sobrecarga de memoria:** El procesamiento orientado a eventos puede generar sobrecarga de memoria o de red al tener que transferir grandes volúmenes de eventos.
* **Potencial para Fugas de Memoria:** El manejo incorrecto de recursos asíncronos, como la falta de desuscripción de observadores, podría llevar a problemas de fugas de memoria. Es crucial gestionar adecuadamente los recursos para evitar problemas de rendimiento y consumo excesivo de memoria.


