## Patrón 2: Observer (comportamiento)

```mermaid
classDiagram
    direction TB

    class Pedido {
        -idPedido: int
        -mesa: int
        -estado: EstadoPedido
        -lineas: List~LineaPedido~
        -observadores: List~PedidoObservador~
        +cambiarEstado(e: EstadoPedido) void
        +agregarObservador(o: PedidoObservador) void
        +quitarObservador(o: PedidoObservador) void
        +notificarObservadores() void
    }
    class PedidoObservador {
        <<interface>>
        +actualizar(p: Pedido) void
    }
    class NotificadorCocina {
        +actualizar(p: Pedido) void
    }
    class NotificadorCaja {
        +actualizar(p: Pedido) void
    }
    class NotificadorMesero {
        +actualizar(p: Pedido) void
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
        -observadores: List~StockObservador~
        +actualizarStock(i: Ingrediente, c: double) void
        +descontarPorPedido(p: Pedido) void
        +agregarObservador(o: StockObservador) void
    }
    class StockObservador {
        <<interface>>
        +alertaStockMinimo(i: Ingrediente) void
    }
    class AlertaInventario {
        +alertaStockMinimo(i: Ingrediente) void
    }
    class Ingrediente {
        -stockActual: double
        -stockMinimo: double
    }

    Pedido o-- PedidoObservador : notifica
    PedidoObservador <|.. NotificadorCocina
    PedidoObservador <|.. NotificadorCaja
    PedidoObservador <|.. NotificadorMesero
    PedidoObservador ..> Pedido : lee el estado
    Pedido --> EstadoPedido
    GestorPedidos ..> Pedido : cambiarEstado()

    GestorInventario o-- StockObservador : notifica
    StockObservador <|.. AlertaInventario
    GestorInventario ..> Ingrediente
    GestorPedidos --> GestorInventario

    note for Pedido "ROL: Subject (pedidos)\nMantiene la lista de observadores\ny los notifica al cambiar el estado"
    note for PedidoObservador "ROL: Observer (pedidos)\nInterfaz que desacopla Pedido\nde las áreas"
    note for NotificadorCocina "ROL: ConcreteObserver"
    note for NotificadorCaja "ROL: ConcreteObserver"
    note for NotificadorMesero "ROL: ConcreteObserver"
    note for GestorPedidos "ROL: Client\nDispara el cambio de estado"
    note for GestorInventario "ROL: Subject (stock)\nNotifica al llegar al nivel mínimo"
    note for StockObservador "ROL: Observer (stock)"
    note for AlertaInventario "ROL: ConcreteObserver\nAvisa al Encargado de Inventario"
```


---
