
## Patrón 1: Decorator (estructural)



```mermaid
classDiagram
    direction TB

    class Producto {
        <<interface>>
        +getDescripcion() String
        +getPrecio() double
        +getIngredientes() List~ItemReceta~
    }
    class ItemMenu {
        <<abstract>>
        -idItem: int
        -nombre: String
        -precioBase: double
        -disponible: boolean
        -receta: List~ItemReceta~
        +getDescripcion() String
        +getPrecio() double
        +getIngredientes() List~ItemReceta~
    }
    class Plato
    class Bebida
    class AdicionDecorator {
        <<abstract>>
        #producto: Producto
        +getDescripcion() String
        +getPrecio() double
        +getIngredientes() List~ItemReceta~
    }
    class AdicionSimple {
        -nombre: String
        -costoExtra: double
        -ingredientes: List~ItemReceta~
    }
    class LineaPedido {
        -producto: Producto
        -cantidad: int
        +getSubtotal() double
    }
    class GestorMenu {
        +agregarAdicion(p: Producto, a: AdicionDecorator) Producto
    }

    Producto <|.. ItemMenu
    ItemMenu <|-- Plato
    ItemMenu <|-- Bebida
    Producto <|.. AdicionDecorator
    AdicionDecorator o-- Producto : decora
    AdicionDecorator <|-- AdicionSimple
    LineaPedido --> Producto
    GestorMenu ..> AdicionDecorator

    note for Producto "ROL: Component\nInterfaz común que usan\ntanto el producto base como\nlas adiciones"
    note for ItemMenu "ROL: ConcreteComponent (base)\nPlato y Bebida son los objetos\nque se envuelven"
    note for AdicionDecorator "ROL: Decorator\nImplementa Producto y guarda\nuna referencia a otro Producto"
    note for AdicionSimple "ROL: ConcreteDecorator\nSuma costoExtra al precio y\nagrega su nombre a la descripción"
    note for LineaPedido "ROL: Client\nTrabaja con Producto sin saber\nsi está decorado o no"
```



---
