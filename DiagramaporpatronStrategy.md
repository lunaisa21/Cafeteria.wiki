
## Patrón 3: Strategy (comportamiento)


```mermaid
classDiagram
    direction TB

    class GestorPedidos {
        +confirmarPedido(p: Pedido) void
    }
    class MotorPromociones {
        +crear(p: Promocion) void
        +modificar(p: Promocion) void
        +eliminar(p: Promocion) void
        +calcularDescuento(p: Pedido) double
    }
    class EstrategiaDescuento {
        <<interface>>
        +calcularDescuento(subtotal: double, p: Promocion) double
    }
    class DescuentoPorDia {
        -dia: DayOfWeek
        +calcularDescuento(subtotal: double, p: Promocion) double
    }
    class DescuentoPorFranja {
        -horaInicio: LocalTime
        -horaFin: LocalTime
        +calcularDescuento(subtotal: double, p: Promocion) double
    }
    class Promocion {
        -nombre: String
        -diasSemana: List~DayOfWeek~
        -horaInicio: LocalTime
        -horaFin: LocalTime
        -porcentaje: double
    }

    GestorPedidos --> MotorPromociones
    MotorPromociones o-- EstrategiaDescuento
    MotorPromociones o-- Promocion
    EstrategiaDescuento <|.. DescuentoPorDia
    EstrategiaDescuento <|.. DescuentoPorFranja
    EstrategiaDescuento ..> Promocion : usa

    note for MotorPromociones "ROL: Context\nRecibe las estrategias y delega\nel cálculo sin condicionales"
    note for EstrategiaDescuento "ROL: Strategy\nContrato común de todas\nlas reglas de descuento"
    note for DescuentoPorDia "ROL: ConcreteStrategy\nEj.: 2x1 los martes"
    note for DescuentoPorFranja "ROL: ConcreteStrategy\nEj.: Happy Hour"
    note for GestorPedidos "ROL: Client\nPide el descuento al confirmar"
```


---

