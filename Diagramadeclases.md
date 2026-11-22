```mermaid
classDiagram
    direction TB

    namespace datos {
        class Usuario {
            -idUsuario: int
            -nombre: String
            -clave: String
            -rol: Rol
        }
        class Rol {
            <<enumeration>>
            ADMINISTRADOR
            MESERO_CAJERO
        }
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
            -descripcion: String
            -precioBase: double
            -disponible: boolean
            -receta: List~ItemReceta~
            +getDescripcion() String
            +getPrecio() double
            +getIngredientes() List~ItemReceta~
        }
        class Plato {
            -tiempoPreparacion: int
            -esVegetariano: boolean
        }
        class Bebida {
            -tamano: String
            -esFria: boolean
        }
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
        class Ingrediente {
            -idIngrediente: int
            -nombre: String
            -stockActual: double
            -stockMinimo: double
            -unidad: String
        }
        class ItemReceta {
            -ingrediente: Ingrediente
            -cantidad: double
        }
        class Pedido {
            -idPedido: int
            -mesa: int
            -fecha: LocalDateTime
            -estado: EstadoPedido
            -lineas: List~LineaPedido~
            -observadores: List~PedidoObservador~
            -subtotal: double
            -descuento: double
            -total: double
            +agregarLinea(l: LineaPedido) void
            +cambiarEstado(e: EstadoPedido) void
            +agregarObservador(o: PedidoObservador) void
            +quitarObservador(o: PedidoObservador) void
            +notificarObservadores() void
            +calcularTotal() double
        }
        class LineaPedido {
            -producto: Producto
            -cantidad: int
            +getSubtotal() double
        }
        class EstadoPedido {
            <<enumeration>>
            PENDIENTE
            EN_PREPARACION
            LISTO
            ENTREGADO
            CANCELADO
        }
        class Promocion {
            -idPromocion: int
            -nombre: String
            -diasSemana: List~DayOfWeek~
            -horaInicio: LocalTime
            -horaFin: LocalTime
            -porcentaje: double
            -activa: boolean
        }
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
        class CierreCaja {
            -fecha: LocalDate
            -totalVentas: double
            -totalEfectivo: double
            -totalTarjeta: double
            -numPedidos: int
            -pedidos: List~Pedido~
        }
    }

    namespace operaciones {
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
        class StockObservador {
            <<interface>>
            +alertaStockMinimo(i: Ingrediente) void
        }
        class AlertaInventario {
            +alertaStockMinimo(i: Ingrediente) void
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
        class MotorPromociones {
            -promociones: List~Promocion~
            -estrategias: List~EstrategiaDescuento~
            +crear(p: Promocion) void
            +modificar(p: Promocion) void
            +eliminar(p: Promocion) void
            +calcularDescuento(p: Pedido) double
        }
        class MetodoPagoStrategy {
            <<interface>>
            +procesar(monto: double) Pago
        }
        class PagoEfectivo {
            +procesar(monto: double) Pago
        }
        class PagoTarjeta {
            +procesar(monto: double) Pago
        }
        class GestorMenu {
            +presentarMenu() List~ItemMenu~
            +configurarMenu(i: ItemMenu) void
            +agregarAdicion(p: Producto, a: AdicionDecorator) Producto
            +ocultarAgotados() void
        }
        class GestorPedidos {
            +crearPedido(mesa: int) Pedido
            +confirmarPedido(p: Pedido) void
            +actualizarEstado(p: Pedido, e: EstadoPedido) void
            +cancelarPedido(p: Pedido) void
            +pagar(p: Pedido, m: MetodoPagoStrategy) Pago
        }
        class GestorInventario {
            -observadores: List~StockObservador~
            +registrarStock(i: Ingrediente) void
            +actualizarStock(i: Ingrediente, c: double) void
            +consultarStock() List~Ingrediente~
            +descontarPorPedido(p: Pedido) void
            +hayStock(p: Producto) boolean
            +agregarObservador(o: StockObservador) void
        }
        class GestorCaja {
            +cerrarCaja(fecha: LocalDate) CierreCaja
            +generarReporte(c: CierreCaja) String
        }
        class GestorAutenticacion {
            +login(nombre: String, clave: String) Usuario
            +tienePermiso(u: Usuario, accion: String) boolean
        }
        class FachadaCafeteria {
            -menu: GestorMenu
            -pedidos: GestorPedidos
            -inventario: GestorInventario
            -promociones: MotorPromociones
            -caja: GestorCaja
            -auth: GestorAutenticacion
        }
        class GenericDAO~T~ {
            <<interface>>
            +crear(t: T) void
            +consultar() List~T~
            +actualizar(t: T) void
            +eliminar(t: T) void
        }
        class ArchivoDAO~T~ {
            -nombreArchivo: String
            -tipo: Class~T~
            +crear(t: T) void
            +consultar() List~T~
            +actualizar(t: T) void
            +eliminar(t: T) void
        }
        class GestorArchivos {
            -rutaBase: String
            +leerJson(archivo: String) String
            +escribirJson(archivo: String, contenido: String) void
        }
    }

    namespace interfaz {
        class InterfazConsola {
            -fachada: FachadaCafeteria
            +mostrarMenuPrincipal() void
            +pedirConfirmacion(msg: String) boolean
            +mostrarError(msg: String) void
        }
        class VentanaPrincipal {
            -fachada: FachadaCafeteria
            +mostrarAlerta(msg: String) void
            +pedirConfirmacion(msg: String) boolean
            +mostrarError(msg: String) void
        }
        class PanelMenu {
            +mostrarItems() void
            +seleccionarAdiciones() void
        }
        class PanelPedidos {
            +mostrarPedidos() void
            +cambiarEstado() void
        }
        class PanelInventario {
            +mostrarStock() void
            +actualizarStock() void
        }
        class PanelCaja {
            +mostrarReporte() void
            +cerrarCaja() void
        }
        class PanelLogin {
            +iniciarSesion() void
        }
    }

    %% Datos
    Usuario --> Rol
    ItemMenu ..|> Producto
    Plato --|> ItemMenu
    Bebida --|> ItemMenu
    AdicionDecorator ..|> Producto
    AdicionDecorator o-- Producto : decora
    AdicionSimple --|> AdicionDecorator
    ItemMenu *-- ItemReceta
    ItemReceta --> Ingrediente
    Pedido *-- LineaPedido
    LineaPedido --> Producto
    Pedido --> EstadoPedido
    Pago --> MetodoPago
    CierreCaja o-- Pedido

    %% Observer
    Pedido o-- PedidoObservador : notifica
    NotificadorCocina ..|> PedidoObservador
    NotificadorCaja ..|> PedidoObservador
    NotificadorMesero ..|> PedidoObservador
    AlertaInventario ..|> StockObservador
    GestorInventario o-- StockObservador : notifica

    %% Strategy descuentos
    DescuentoPorDia ..|> EstrategiaDescuento
    DescuentoPorFranja ..|> EstrategiaDescuento
    MotorPromociones o-- EstrategiaDescuento
    MotorPromociones o-- Promocion

    %% Strategy pagos
    PagoEfectivo ..|> MetodoPagoStrategy
    PagoTarjeta ..|> MetodoPagoStrategy
    GestorPedidos ..> MetodoPagoStrategy
    GestorPedidos ..> Pago

    %% Logica
    GestorPedidos --> GestorInventario
    GestorPedidos --> MotorPromociones
    GestorPedidos ..> Pedido
    GestorMenu --> GestorInventario
    GestorMenu ..> ItemMenu
    GestorInventario ..> Ingrediente
    GestorCaja ..> CierreCaja
    GestorAutenticacion ..> Usuario
    FachadaCafeteria --> GestorMenu
    FachadaCafeteria --> GestorPedidos
    FachadaCafeteria --> GestorInventario
    FachadaCafeteria --> MotorPromociones
    FachadaCafeteria --> GestorCaja
    FachadaCafeteria --> GestorAutenticacion

    %% Persistencia JSON/TXT
    ArchivoDAO ..|> GenericDAO : implementa
    ArchivoDAO ..> GestorArchivos
    GestorMenu --> ArchivoDAO
    GestorInventario --> ArchivoDAO
    GestorPedidos --> ArchivoDAO
    MotorPromociones --> ArchivoDAO
    GestorAutenticacion --> ArchivoDAO
    GestorCaja --> ArchivoDAO

    %% Doble interfaz
    InterfazConsola --> FachadaCafeteria
    VentanaPrincipal --> FachadaCafeteria
    VentanaPrincipal --> PanelLogin
    VentanaPrincipal --> PanelMenu
    VentanaPrincipal --> PanelPedidos
    VentanaPrincipal --> PanelInventario
    VentanaPrincipal --> PanelCaja
```