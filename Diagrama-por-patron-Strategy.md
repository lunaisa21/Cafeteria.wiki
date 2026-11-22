## Patrón 3: Strategy (comportamiento)

```mermaid
classDiagram
    direction TB

    class GestorPedidos {
        +confirmarPedido(p: Pedido) void
        +pagar(p: Pedido, m: MetodoPagoStrategy) Pago
    }

    class MotorPromociones {
        -promociones: List~Promocion~
        -estrategias: List~EstrategiaDescuento~
        +crear(p: Promocion) void
        +modificar(p: Promocion) void
        +eliminar(p: Promocion) void
        +calcularDescuento(p: Pedido) double
    }
    class EstrategiaDescuento {
        <<interface>>
        +aplica(p: Promocion, fecha: LocalDateTime) boolean
        +calcularDescuento(subtotal: double, p: Promocion) double
    }
    class DescuentoPorDia {
        +aplica(p: Promocion, fecha: LocalDateTime) boolean
        +calcularDescuento(subtotal: double, p: Promocion) double
    }
    class DescuentoPorFranja {
        +aplica(p: Promocion, fecha: LocalDateTime) boolean
        +calcularDescuento(subtotal: double, p: Promocion) double
    }
    class Promocion {
        -nombre: String
        -diasSemana: List~DayOfWeek~
        -horaInicio: LocalTime
        -horaFin: LocalTime
        -porcentaje: double
        -activa: boolean
    }

    class MetodoPagoStrategy {
        <<interface>>
        +procesar(monto: double) Pago
    }
    class PagoEfectivo
    class PagoTarjeta
    class Pago {
        -monto: double
        -metodo: MetodoPago
        -fecha: LocalDateTime
    }
    class MetodoPago {
        <<enumeration>>
        EFECTIVO
        TARJETA
    }

    GestorPedidos --> MotorPromociones
    MotorPromociones o-- EstrategiaDescuento
    MotorPromociones o-- Promocion
    EstrategiaDescuento <|.. DescuentoPorDia
    EstrategiaDescuento <|.. DescuentoPorFranja
    EstrategiaDescuento ..> Promocion : evalúa

    GestorPedidos ..> MetodoPagoStrategy
    MetodoPagoStrategy <|.. PagoEfectivo
    MetodoPagoStrategy <|.. PagoTarjeta
    MetodoPagoStrategy ..> Pago : crea
    Pago --> MetodoPago

    note for MotorPromociones "ROL: Context (descuentos)\nRecibe las estrategias y delega\nel cálculo sin condicionales"
    note for EstrategiaDescuento "ROL: Strategy (descuentos)"
    note for DescuentoPorDia "ROL: ConcreteStrategy\nEj.: 2x1 los martes"
    note for DescuentoPorFranja "ROL: ConcreteStrategy\nEj.: Happy Hour"
    note for GestorPedidos "ROL: Client (descuentos)\nContext (pagos)"
    note for MetodoPagoStrategy "ROL: Strategy (pagos)"
    note for PagoEfectivo "ROL: ConcreteStrategy"
    note for PagoTarjeta "ROL: ConcreteStrategy"
```

---


