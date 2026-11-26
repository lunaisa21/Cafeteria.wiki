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
            +puedeAdministrar() boolean
        }
        class Producto {
            <<interface>>
            +getDescripcion() String
            +getPrecio() double
        }
        class ItemMenu {
            <<abstract>>
            -idItem: int
            -nombre: String
            -descripcion: String
            -precioBase: double
            -disponible: boolean
            -receta: Map~Ingrediente, Double~
            +getDescripcion() String
            +getPrecio() double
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
            -producto: Producto
            -nombre: String
            -costoExtra: double
            +getDescripcion() String
            +getPrecio() double
        }
        class Ingrediente {
            -idIngrediente: int
            -nombre: String
            -stockActual: double
            -stockMinimo: double
        }
        class Pedido {
            -idPedido: int
            -mesa: int
            -fecha: LocalDateTime
            -estado: EstadoPedido
            -metodoPago: MetodoPago
            -lineas: List~LineaPedido~
            -subtotal: double
            -descuento: double
            -total: double
            -stockDescontado: boolean
            +agregarLinea(l: LineaPedido) void
            +calcularSubtotal() double
            +cambiarEstado(e: EstadoPedido) void
            +agregarObservador(o: PedidoObservador) void
            +notificarObservadores() void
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
        class MetodoPago {
            <<enumeration>>
            EFECTIVO
            TARJETA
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
        class CierreCaja {
            -fecha: LocalDate
            -totalVentas: double
            -numPedidos: int
        }
    }

    namespace operaciones {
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
        class StockObservador {
            <<interface>>
            +alertaStockMinimo(i: Ingrediente) void
        }
        class AlertaInventario {
            +alertaStockMinimo(i: Ingrediente) void
        }
        class EstrategiaDescuento {
            <<interface>>
            +calcularDescuento(subtotal: double, p: Promocion) double
        }
        class DescuentoPorDia {
            +calcularDescuento(subtotal: double, p: Promocion) double
        }
        class DescuentoPorFranja {
            +calcularDescuento(subtotal: double, p: Promocion) double
        }
        class MotorPromociones {
            +crear(p: Promocion) void
            +modificar(p: Promocion) void
            +eliminar(p: Promocion) void
            +calcularDescuento(p: Pedido) double
        }
        class GestorMenu {
            +presentarMenu() List~ItemMenu~
            +agregarAdicion(p: Producto, a: AdicionDecorator) Producto
            +ocultarAgotados() void
        }
        class GestorPedidos {
            +crearPedido(mesa: int) Pedido
            +confirmarPedido(p: Pedido) void
            +actualizarEstado(p: Pedido, e: EstadoPedido) void
            +cancelarPedido(p: Pedido) void
        }
        class GestorInventario {
            +actualizarStock(i: Ingrediente, c: double) void
            +descontarPorPedido(p: Pedido) void
            +reponerPorPedido(p: Pedido) void
            +hayStock(p: Producto) boolean
        }
        class GestorCaja {
            +cerrarCaja(fecha: LocalDate) CierreCaja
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
            +iniciarSesion(nombre: String, clave: String) Usuario
            +crearPedido(mesa: int) Pedido
            +cerrarCaja() CierreCaja
        }
        class GenericDAO~T~ {
            <<interface>>
            +crear(t: T) void
            +consultar() List~T~
            +actualizar(t: T) void
            +eliminar(t: T) void
        }
        class ItemMenuDAO {
            +consultarDisponibles() List~ItemMenu~
        }
        class IngredienteDAO {
            +consultarBajoMinimo() List~Ingrediente~
        }
        class PedidoDAO {
            +consultarPorFecha(f: LocalDate) List~Pedido~
        }
        class PromocionDAO {
            +consultarActivas() List~Promocion~
        }
        class UsuarioDAO {
            +buscarPorNombre(n: String) Usuario
        }
        class CierreCajaDAO {
            +consultarPorFecha(f: LocalDate) CierreCaja
        }
        class GestorConexion {
            -url: String
            -usuario: String
            -clave: String
            +obtenerConexion() Connection
        }
    }

    namespace interfaz {
        class InterfazConsola {
            -fachada: FachadaCafeteria
            +pedirConfirmacion(msg: String) boolean
            +mostrarError(msg: String) void
        }
        class VentanaPrincipal {
            -fachada: FachadaCafeteria
            +mostrarAlerta(msg: String) void
            +pedirConfirmacion(msg: String) boolean
            +mostrarError(msg: String) void
        }
    }

    %% Datos
    Usuario --> Rol
    ItemMenu ..|> Producto
    Plato --|> ItemMenu
    Bebida --|> ItemMenu
    AdicionDecorator ..|> Producto
    AdicionDecorator o-- Producto : decora
    ItemMenu --> Ingrediente
    Pedido *-- LineaPedido
    LineaPedido --> Producto
    Pedido --> EstadoPedido
    Pedido --> MetodoPago
    CierreCaja o-- Pedido

    %% Observer
    Pedido o-- PedidoObservador : notifica
    NotificadorCocina ..|> PedidoObservador
    NotificadorCaja ..|> PedidoObservador
    NotificadorMesero ..|> PedidoObservador
    GestorPedidos --> PedidoObservador
    AlertaInventario ..|> StockObservador
    GestorInventario o-- StockObservador : alerta stock minimo

    %% Strategy
    DescuentoPorDia ..|> EstrategiaDescuento
    DescuentoPorFranja ..|> EstrategiaDescuento
    MotorPromociones o-- EstrategiaDescuento
    MotorPromociones o-- Promocion

    %% Logica
    GestorPedidos --> GestorInventario
    GestorPedidos --> MotorPromociones
    GestorMenu --> GestorInventario
    FachadaCafeteria --> GestorMenu
    FachadaCafeteria --> GestorPedidos
    FachadaCafeteria --> GestorInventario
    FachadaCafeteria --> MotorPromociones
    FachadaCafeteria --> GestorCaja
    FachadaCafeteria --> GestorAutenticacion

    %% Persistencia PostgreSQL (Neon) con JDBC/DAO
    ItemMenuDAO ..|> GenericDAO
    IngredienteDAO ..|> GenericDAO
    PedidoDAO ..|> GenericDAO
    PromocionDAO ..|> GenericDAO
    UsuarioDAO ..|> GenericDAO
    CierreCajaDAO ..|> GenericDAO
    ItemMenuDAO ..> GestorConexion
    IngredienteDAO ..> GestorConexion
    PedidoDAO ..> GestorConexion
    PromocionDAO ..> GestorConexion
    UsuarioDAO ..> GestorConexion
    CierreCajaDAO ..> GestorConexion
    GestorMenu --> ItemMenuDAO
    GestorInventario --> IngredienteDAO
    GestorPedidos --> PedidoDAO
    MotorPromociones --> PromocionDAO
    GestorAutenticacion --> UsuarioDAO
    GestorCaja --> CierreCajaDAO

    %% Doble interfaz
    InterfazConsola --> FachadaCafeteria
    VentanaPrincipal --> FachadaCafeteria
```