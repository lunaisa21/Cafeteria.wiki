## Patrón 2: Observer (comportamiento)

```mermaid
classDiagram
    direction TB

    class Pedido {
        -mesa: int
        -estado: EstadoPedido
        -lineas: List~LineaPedido~
        +cambiarEstado(e: EstadoPedido) void
        +agregarObservador(o: PedidoObservador) void
        +notificarObservadores() void
    }
    class PedidoObservador {
        <<interface>>
        +actualizar(p: Pedido) void
    }
    class NotificadorCocina {
        +actualizar(p: Pedido) void
        +mostrarAlertaCocina(p: Pedido) void
    }
    class NotificadorCaja {
        +actualizar(p: Pedido) void
        +mostrarAlertaCaja(p: Pedido) void
    }
    class NotificadorMesero {
        +actualizar(p: Pedido) void
        +mostrarAlertaMesero(p: Pedido) void
    }
    class EstadoPedido {
        <<enumeration>>
        PENDIENTE
        EN_PREPARACION
        LISTO
        ENTREGADO
        CANCELADO
    }
    class GestorPedidos {
        +actualizarEstado(p: Pedido, e: EstadoPedido) void
    }
    class GestorInventario {
        +actualizarStock(i: Ingrediente, c: double) void
        +descontarPorPedido(p: Pedido) void
    }
    class StockObservador {
        <<interface>>
        +alertaStockMinimo(i: Ingrediente) void
    }
    class Ingrediente {
        -nombre: String
        -stockActual: double
        -stockMinimo: double
    }

    Pedido o-- PedidoObservador : notifica
    PedidoObservador <|.. NotificadorCocina
    PedidoObservador <|.. NotificadorCaja
    PedidoObservador <|.. NotificadorMesero
    Pedido --> EstadoPedido
    GestorPedidos ..> Pedido : cambiarEstado()

    GestorInventario o-- StockObservador : alerta stock mínimo
    GestorInventario ..> Ingrediente
    GestorPedidos --> GestorInventario

    note for Pedido "ROL: Subject (pedidos)\nMantiene los observadores y los\nnotifica al cambiar el estado"
    note for PedidoObservador "ROL: Observer (pedidos)\nInterfaz que desacopla Pedido\nde las áreas"
    note for NotificadorCocina "ROL: ConcreteObserver"
    note for NotificadorCaja "ROL: ConcreteObserver"
    note for NotificadorMesero "ROL: ConcreteObserver"
    note for GestorPedidos "ROL: Client\nDispara el cambio de estado"
    note for GestorInventario "ROL: Subject (stock)\nAlerta al llegar al nivel mínimo"
    note for StockObservador "ROL: Observer (stock)"
```


---
