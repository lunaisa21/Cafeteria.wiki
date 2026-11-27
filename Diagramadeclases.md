```mermaid
%%{init: {"theme": "base", "themeVariables": {"fontSize": "18px", "primaryColor": "#F3F4F6", "primaryTextColor": "#111827", "primaryBorderColor": "#374151", "lineColor": "#6B7280", "secondaryColor": "#FEF3C7", "tertiaryColor": "#E0F2FE"}, "class": {"useMaxWidth": false}}}%%
classDiagram
direction LR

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
        +agregarIngrediente(ingrediente: Ingrediente, cantidad: double) void
    }
    class Plato {
        -tiempoPreparacion: int
        -esVegetariano: boolean
        +getDescripcion() String
        +getPrecio() double
    }
    class Bebida {
        -tamano: String
        -esFria: boolean
        +getDescripcion() String
        +getPrecio() double
    }
    class AdicionDecorator {
        <<Decorator>>
        -producto: Producto
        -nombre: String
        -costoExtra: double
        -disponible: boolean
        -receta: Map~Ingrediente, Double~
        +getDescripcion() String
        +getPrecio() double
        +agregarIngrediente(ingrediente: Ingrediente, cantidad: double) void
        +aplicarA(p: Producto) AdicionDecorator
        +productoBase(p: Producto)$ Producto
    }
    class Ingrediente {
        -idIngrediente: int
        -nombre: String
        -stockActual: double
        -stockMinimo: double
        +estaBajoMinimo() boolean
        +hayStock(cantidadRequerida: double) boolean
        +descontar(cantidad: double) void
        +reponer(cantidad: double) void
    }
    class Pedido {
        <<Subject>>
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
        -observadores: List~PedidoObservador~
        +agregarLinea(l: LineaPedido) void
        +eliminarLinea(indice: int) void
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
        +tieneRestriccionDia() boolean
        +tieneFranja() boolean
        +aplicaDia(dia: DayOfWeek) boolean
        +aplicaFranja(hora: LocalTime) boolean
    }
    class CierreCaja {
        -fecha: LocalDate
        -totalVentas: double
        -numPedidos: int
        -pedidos: List~Pedido~
        +generarReporte() String
    }
}

namespace Operaciones {
    class PedidoObservador {
        <<interface>>
        +actualizar(p: Pedido) void
    }
    class NotificadorCocina {
        <<ConcreteObserver>>
        -receptor: Consumer~String~
        +setReceptor(receptor: Consumer~String~) void
        +actualizar(pedido: Pedido) void
        +mostrarAlertaCocina(pedido: Pedido) void
    }
    class NotificadorCaja {
        <<ConcreteObserver>>
        -receptor: Consumer~String~
        +setReceptor(receptor: Consumer~String~) void
        +actualizar(pedido: Pedido) void
        +mostrarAlertaCaja(pedido: Pedido) void
    }
    class NotificadorMesero {
        <<ConcreteObserver>>
        -receptor: Consumer~String~
        +setReceptor(receptor: Consumer~String~) void
        +actualizar(pedido: Pedido) void
        +mostrarAlertaMesero(pedido: Pedido) void
    }
    class StockObservador {
        <<interface>>
        +alertaStockMinimo(i: Ingrediente) void
    }
    class AlertaInventario {
        <<ConcreteObserver>>
        -receptor: Consumer~String~
        +setReceptor(receptor: Consumer~String~) void
        +alertaStockMinimo(i: Ingrediente) void
    }
    class EstrategiaDescuento {
        <<interface>>
        +calcularDescuento(subtotal: double, p: Promocion, momento: LocalDateTime) double
        +calcularDescuento(subtotal: double, p: Promocion) double
        +aplicarPorcentaje(subtotal: double, porcentaje: double)$ double
    }
    class DescuentoPorDia {
        <<ConcreteStrategy>>
        +calcularDescuento(subtotal: double, p: Promocion, momento: LocalDateTime) double
    }
    class DescuentoPorFranja {
        <<ConcreteStrategy>>
        +calcularDescuento(subtotal: double, p: Promocion, momento: LocalDateTime) double
    }
    class MotorPromociones {
        <<Context>>
        -promocionDAO: PromocionDAO
        -estrategiaDia: EstrategiaDescuento
        -estrategiaFranja: EstrategiaDescuento
        -promociones: List~Promocion~
        +crear(p: Promocion) void
        +modificar(p: Promocion) void
        +eliminar(p: Promocion) void
        +consultarTodas() List~Promocion~
        +consultarActivas() List~Promocion~
        +calcularDescuento(pedido: Pedido) double
        +mejorPromocion(subtotal: double, momento: LocalDateTime) Optional~Promocion~
    }
    class GestorMenu {
        -itemMenuDAO: ItemMenuDAO
        -inventario: GestorInventario
        -catalogoAdiciones: List~AdicionDecorator~
        +presentarMenu() List~ItemMenu~
        +consultarTodos() List~ItemMenu~
        +presentarMenuFiltrado(soloVegetarianos: boolean, soloBebidasFrias: Boolean) List~ItemMenu~
        +agregarAdicion(p: Producto, a: AdicionDecorator) Producto
        +ocultarAgotados() void
        +registrarItem(item: ItemMenu) void
        +actualizarItem(item: ItemMenu) void
        +eliminarItem(item: ItemMenu) void
        +registrarAdicion(plantilla: AdicionDecorator) void
        +getAdicionesDisponibles() List~AdicionDecorator~
    }
    class GestorPedidos {
        -inventario: GestorInventario
        -promociones: MotorPromociones
        -pedidoDAO: PedidoDAO
        -notificadorCocina: PedidoObservador
        -notificadorCaja: PedidoObservador
        -notificadorMesero: PedidoObservador
        +crearPedido(mesa: int) Pedido
        +confirmarPedido(p: Pedido) void
        +actualizarEstado(p: Pedido, nuevoEstado: EstadoPedido) void
        +cancelarPedido(p: Pedido) void
        +asignarMetodoPago(p: Pedido, metodo: MetodoPago) void
        +consultarTodos() List~Pedido~
        +consultarPorFecha(fecha: LocalDate) List~Pedido~
    }
    class GestorInventario {
        <<Subject>>
        -ingredienteDAO: IngredienteDAO
        -observadores: List~StockObservador~
        -ingredientes: Map~Integer, Ingrediente~
        +agregarObservador(o: StockObservador) void
        +eliminarObservador(o: StockObservador) void
        +registrarIngrediente(i: Ingrediente) void
        +actualizarStock(i: Ingrediente, nuevaCantidad: double) void
        +reponerStock(i: Ingrediente, cantidadAdicional: double) void
        +consultarStock() List~Ingrediente~
        +consultarBajoMinimo() List~Ingrediente~
        +hayStock(p: Producto) boolean
        +hayStock(p: Producto, cantidad: int) boolean
        +hayStock(pedido: Pedido) boolean
        +descontarPorPedido(p: Pedido) void
        +reponerPorPedido(p: Pedido) void
    }
    class GestorCaja {
        -cierreCajaDAO: CierreCajaDAO
        -pedidoDAO: PedidoDAO
        +cerrarCaja(fecha: LocalDate) CierreCaja
        +consultarCierre(fecha: LocalDate) CierreCaja
        +consultarHistorial() List~CierreCaja~
    }
    class GestorAutenticacion {
        -usuarioDAO: UsuarioDAO
        +login(nombre: String, clave: String) Usuario
        +tienePermiso(u: Usuario, accion: String) boolean
        +registrarUsuario(u: Usuario) void
        +consultarUsuarios() List~Usuario~
    }
    class FachadaCafeteria {
        <<Facade>>
        -menu: GestorMenu
        -pedidos: GestorPedidos
        -inventario: GestorInventario
        -promociones: MotorPromociones
        -caja: GestorCaja
        -auth: GestorAutenticacion
        -usuarioActual: Usuario
        +iniciarSesion(nombre: String, clave: String) Usuario
        +cerrarSesion() void
        +tienePermiso(accion: String) boolean
        +configurarReceptoresAlertas(...) void
        +presentarMenu() List~ItemMenu~
        +presentarMenuFiltrado(...) List~ItemMenu~
        +agregarAdicion(p: Producto, a: AdicionDecorator) Producto
        +crearPedido(mesa: int) Pedido
        +agregarProductoAPedido(...) void
        +confirmarPedido(pedido: Pedido) void
        +actualizarEstadoPedido(...) void
        +cancelarPedido(pedido: Pedido) void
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
        +consultarPorFecha(fecha: LocalDate) List~Pedido~
    }
    class PromocionDAO {
        +consultarActivas() List~Promocion~
    }
    class UsuarioDAO {
        +buscarPorNombre(nombre: String) Usuario
    }
    class CierreCajaDAO {
        +consultarPorFecha(fecha: LocalDate) CierreCaja
    }
    class GestorConexion {
        <<Singleton>>
        -instancia: GestorConexion$
        -url: String
        -usuario: String
        -clave: String
        +getInstancia(url: String, usuario: String, clave: String)$ GestorConexion
        +getInstancia()$ GestorConexion
        +estaInicializado()$ boolean
        +obtenerConexion() Connection
    }
}

namespace Interfaz {
    class InterfazConsola {
        -fachada: FachadaCafeteria
        +iniciar() void
        +pedirConfirmacion(msg: String) boolean
        +mostrarError(msg: String) void
    }
    class VentanaPrincipal {
        -fachada: FachadaCafeteria
        +iniciar() void
        +mostrarAlerta(msg: String) void
        +pedirConfirmacion(msg: String) boolean
        +mostrarError(msg: String) void
    }
    class Main {
        +main(args: String[])$ void
        +crearFachadaEnMemoria()$ FachadaCafeteria
    }
}

%% Datos y Decorator
Usuario --> Rol
ItemMenu ..|> Producto : Component
Plato --|> ItemMenu
Bebida --|> ItemMenu
AdicionDecorator ..|> Producto : Decorator
AdicionDecorator o-- Producto : decora
AdicionDecorator --> Ingrediente : receta
ItemMenu --> Ingrediente : receta
Pedido *-- LineaPedido
LineaPedido --> Producto
Pedido --> EstadoPedido
Pedido --> MetodoPago
CierreCaja o-- Pedido

%% Observer
Pedido o-- PedidoObservador : Subject notifica Observer
NotificadorCocina ..|> PedidoObservador
NotificadorCaja ..|> PedidoObservador
NotificadorMesero ..|> PedidoObservador
GestorPedidos --> PedidoObservador
AlertaInventario ..|> StockObservador
GestorInventario o-- StockObservador : Subject notifica stock minimo

%% Strategy
DescuentoPorDia ..|> EstrategiaDescuento
DescuentoPorFranja ..|> EstrategiaDescuento
MotorPromociones o-- EstrategiaDescuento : Context usa Strategy
MotorPromociones o-- Promocion

%% Logica y Facade
GestorPedidos --> GestorInventario
GestorPedidos --> MotorPromociones
GestorMenu --> GestorInventario
GestorMenu o-- AdicionDecorator : catalogo
FachadaCafeteria --> GestorMenu
FachadaCafeteria --> GestorPedidos
FachadaCafeteria --> GestorInventario
FachadaCafeteria --> MotorPromociones
FachadaCafeteria --> GestorCaja
FachadaCafeteria --> GestorAutenticacion
FachadaCafeteria --> NotificadorCocina
FachadaCafeteria --> NotificadorCaja
FachadaCafeteria --> NotificadorMesero
FachadaCafeteria --> AlertaInventario
FachadaCafeteria --> Usuario

%% Persistencia PostgreSQL (Neon) con JDBC/DAO + Singleton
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
GestorCaja --> CierreCajaDAO
GestorCaja --> PedidoDAO
MotorPromociones --> PromocionDAO
GestorAutenticacion --> UsuarioDAO

%% Doble Interfaz y Punto de Entrada
InterfazConsola --> FachadaCafeteria : usa Facade
VentanaPrincipal --> FachadaCafeteria : usa Facade
Main ..> FachadaCafeteria
Main ..> InterfazConsola
Main ..> VentanaPrincipal
Main ..> GestorConexion
```