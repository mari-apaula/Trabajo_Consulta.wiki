## Patrón Observer


### ¿Qué es?

Este patrón define una relación de uno a muchos entre objetos, de modo que cuando un objeto (llamado "sujeto" u "observable") cambia su estado, todos los objetos dependientes (llamados "observadores") son notificados y actualizados automáticamente. Este patrón facilita la implementación de sistemas en los que un cambio en un componente desencadena actualizaciones en otros componentes sin que estos últimos tengan un conocimiento directo del componente que cambió.

### La idea principal del patrón Observer es:

* Tener un objeto "sujeto" (subject) que es observado
* Tener "observadores" (observers) que son los objetos que quieren recibir notificaciones de cambios del sujeto

Cuando ocurre un cambio de estado en el sujeto, éste notifica a todos los observadores registrados

## Esto permite desacoplar

* El objeto sujeto no conoce a los observadores explícitamente
* Los observadores no necesitan sondear cambios en el sujeto

### VENTAJAS 
**Desacoplamiento:** El patrón Observer permite desacoplar el sujeto (observable) de sus observadores. El sujeto no necesita conocer los detalles internos de los observadores, y viceversa. Esto promueve un diseño más modular y flexible.

**Escalabilidad:** Puedes tener múltiples observadores registrados para un sujeto, y puedes agregar o quitar observadores sin afectar el sujeto o los otros observadores. Esto facilita la escalabilidad del sistema, ya que puedes introducir nuevos componentes sin cambiar el código existente.

**Reutilización de Código:** Gracias al desacoplamiento, los observadores pueden ser reutilizados en diferentes contextos o con diferentes sujetos sin necesidad de modificaciones. Esto promueve la reutilización de código y la modularidad.

### DESVENTAJAS

* **Potencial para Problemas de Rendimiento:** En sistemas con un gran número de observadores o con eventos que se producen con frecuencia, la notificación y actualización de todos los observadores puede generar una carga adicional en el rendimiento del sistema. Esto es especialmente cierto si los observadores realizan operaciones intensivas en términos de recursos.

* **Complejidad Aumentada:** A medida que se agregan más observadores y se introducen más interacciones entre sujetos y observadores, la complejidad del diseño puede aumentar. La comprensión de la relación entre los sujetos y los observadores puede volverse más difícil a medida que el sistema crece.

