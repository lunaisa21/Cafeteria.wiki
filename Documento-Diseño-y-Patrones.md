# Documento de Diseño y Patrones de Diseño

Este documento detalla las decisiones de diseño tomadas para el sistema de cafetería, enfocándose en la resolución de problemas mediante patrones de diseño y su relación con los principios SOLID.

## 1. Áreas con Variación o Cambio Frecuente
Para garantizar la mantenibilidad del software, identificamos tres áreas críticas donde los requisitos cambian constantemente en un negocio de cafetería:

1. **Creación y personalización de productos:** El menú cambia por temporadas y los clientes piden adiciones (leche de almendras, extra queso, tamaños). Un diseño rígido requeriría crear una clase nueva por cada combinación posible (código repetido e inmanejable).
2. **Ciclo de vida del pedido:** Las reglas del flujo de un pedido pueden cambiar (nuevos estados) y las áreas a notificar pueden variar (añadir a un domiciliario o cambiar la alerta de cocina). Acoplar el pedido a las áreas físicas genera un código difícil de modificar.
3. **Políticas de precios y promociones:** Las ofertas (Happy Hour, 2x1 los martes, descuento estudiante) cambian frecuentemente. Llenar la clase principal de condicionales `if-else` violaría el principio de Abierto/Cerrado (SOLID).

---

## 2. Problemas de Diseño y Soluciones (Patrones Aplicados)

### Patrón 1: Decorator (Estructural)
* **Problema del proyecto:** El requerimiento RQ02 y RQ08 exige permitir adiciones a bebidas y platos que modifiquen el precio y la descripción. Si usamos herencia (ej. `Cafe`, `CafeConLeche`, `CafeConLecheYCanela`), el número de clases crece exponencialmente.
* **Solución:** El patrón **Decorator** nos permite envolver un objeto base (ej. un Café) con clases "decoradoras" (AdiciónLeche, AdiciónCanela) que suman su costo y descripción dinámicamente.
* **Alternativa descartada:** Herencia múltiple. Se descartó porque en Java no es posible y generaría una explosión de subclases.
* **Relación SOLID:** Cumple el principio **Open/Closed** (podemos añadir nuevas adiciones creando nuevas clases sin tocar el código del Café base) y **Single Responsibility** (cada adición maneja su propio precio).
* **Ventajas:** Alta flexibilidad en tiempo de ejecución. **Desventajas:** Genera muchas clases pequeñas que pueden confundir si no se documentan bien.

### Patrón 2: Observer (Comportamiento)
* **Problema del proyecto:** El requerimiento RQ09 pide enviar avisos automáticos a cocina, caja y mesero cuando cambia el estado de un pedido. Un diseño ingenuo haría que la clase `Pedido` instancie directamente a `Cocina` y `Caja`, acoplando el núcleo del negocio a las interfaces de usuario.
* **Solución:** El patrón **Observer**. La clase `Pedido` (Sujeto) mantendrá una lista de observadores. Cuando cambie de estado, notificará a todos los suscritos (`CocinaObserver`, `CajaObserver`, `MeseroObserver`).
* **Alternativa descartada:** Uso de un patrón `Mediator` centralizado. Se descartó porque para este alcance, Observer es más directo y cumple con el objetivo de desacoplar el pedido de las áreas.
* **Relación SOLID:** Cumple **Open/Closed** (podemos añadir un nuevo observador para "Domiciliario" sin tocar la clase Pedido) y **Dependency Inversion** (Pedido depende de una interfaz `IObservador`, no de las clases concretas).
* **Ventajas:** Bajo acoplamiento. **Desventajas:** Puede haber fugas de memoria si los observadores no se eliminan cuando ya no se necesitan.

### Patrón 3: Strategy (Comportamiento)
* **Problema del proyecto:** El requerimiento RQ05 pide crear promociones por horario o día. Un diseño ingenuo llenaría la clase `CalculadoraDePrecios` de condicionales: `if (esMartes && hora > 14)`.
* **Solución:** El patrón **Strategy**. Se crea una interfaz `IEstrategiaDescuento` y clases concretas como `DescuentoHappyHour`, `DescuentoMartes`, `SinDescuento`. La calculadora recibe la estrategia adecuada y aplica el cálculo sin usar condicionales.
* **Alternativa descartada:** Uso de un `switch` gigante con las reglas de descuento. Se descartó porque cada nueva promoción obligaría a modificar y recompilar la clase principal.
* **Relación SOLID:** Cumple **Open/Closed** (nuevas promociones son nuevas clases, no modificaciones) y **Single Responsibility** (cada clase de descuento hace solo su cálculo).
* **Ventajas:** Fácil de testear y expandir. **Desventajas:** El cliente (la UI) debe conocer las estrategias para asignarlas.

### Patrón 4: Builder (Creacional)
* **Problema del proyecto:** El requerimiento RQ04 pide armar combos paso a paso con múltiples opciones (entrada, plato fuerte, bebida, postre). Si usamos un constructor tradicional, tendríamos un constructor con 10 parámetros, donde es fácil equivocarse de orden.
* **Solución:** El patrón **Builder**. Permite construir el objeto `Combo` paso a paso (`conEntrada()`, `conBebida()`, `construir()`), validando que el combo esté completo antes de instanciarlo.
* **Alternativa descartada:** Patrón Factory. Se descartó porque Factory crea objetos de una vez, y aquí necesitamos un proceso de construcción paso a paso.
* **Relación SOLID:** Cumple **Single Responsibility** (separa la construcción compleja de la representación del objeto).
* **Ventajas:** Código legible y seguro para el armado de combos. **Desventajas:** Requiere crear una clase Builder por cada tipo de objeto complejo.

---

## 3. Arquitectura General

Para cumplir con el requisito de tener una versión por consola y una interfaz gráfica usando el mismo núcleo, se diseñó una arquitectura en capas (separación de responsabilidades):

* **Paquete `modelo`:** Contiene las entidades del negocio (Producto, Pedido, Combo, Ingrediente).
* **Paquete `logica` (Núcleo):** Contiene los servicios y la aplicación de los patrones (CalculadoraPrecios con Strategy, GestorPedidos con Observer). **No tiene dependencias de interfaces de usuario.**
* **Paquete `consola`:** Implementación de la interfaz por línea de comandos.
* **Paquete `gui`:** Implementación de la interfaz gráfica (Swing/JavaFX).
* **Paquete `persistencia`:** Manejo de lectura/escritura de archivos para simular la base de datos.

*Nota: En esta sección se enlazan los diagramas UML de clases y secuencia alojados en las otras páginas de esta Wiki.*