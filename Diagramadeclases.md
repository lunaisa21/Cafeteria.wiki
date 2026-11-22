Diagrama de Casos de Uso — Sistema de Gestión de Cafetería/Restaurante
Sistema de gestión de pedidos, caja e inventario. Proyecto de Ingeniería de Software.
Diagrama
```mermaid
flowchart LR
    Cliente["Cliente"]:::actor
    Mesero["Mesero"]:::actor
    Cocina["Cocina"]:::actor
    Cajero["Cajero"]:::actor
    Admin["Administrador"]:::actor
    Inv["Encargado de Inventario"]:::actor
    Timer["Sistema / Temporizador"]:::sys

    subgraph SYS["Sistema de Gestión de Cafetería/Restaurante"]
        UC01(["Iniciar sesión"]):::uc
        UC02(["Consultar menú"]):::uc
        UC03(["Tomar / gestionar pedido"]):::uc
        UC04(["Agregar adiciones"]):::uc
        UC05(["Aplicar promoción vigente"]):::uc
        UC06(["Confirmar pedido"]):::uc
        UC07(["Descontar inventario"]):::uc
        UC08(["Cancelar pedido"]):::uc
        UC09(["Solicitar confirmación"]):::uc
        UC10(["Actualizar estado del pedido"]):::uc
        UC11(["Enviar aviso automático"]):::uc
        UC12(["Realizar cierre de caja"]):::uc
        UC13(["Generar reporte de ventas"]):::uc
        UC14(["Configurar menú"]):::uc
        UC15(["Gestionar promociones"]):::uc
        UC16(["Eliminar información"]):::uc
        UC17(["Registrar / actualizar stock"]):::uc
        UC18(["Consultar stock en tiempo real"]):::uc
        UC19(["Bloquear / ocultar producto sin stock"]):::uc
        UC20(["Alertar stock mínimo"]):::uc
        UC21(["Activar promociones por franja horaria"]):::uc
    end

    Cliente --- UC02
    Mesero --- UC02
    Mesero --- UC03
    Mesero --- UC08
    Mesero --- UC10
    Cocina --- UC10
    Cajero --- UC12
    Admin --- UC14
    Admin --- UC15
    Admin --- UC16
    Inv --- UC17
    Inv --- UC18
    Mesero --- UC01
    Cocina --- UC01
    Cajero --- UC01
    Admin --- UC01
    Inv --- UC01
    UC11 --- Mesero
    UC11 --- Cocina
    UC11 --- Cajero
    UC20 --- Inv
    Timer --- UC21
    Timer --- UC19

    UC03 -. "«include»" .-> UC02
    UC03 -. "«include»" .-> UC06
    UC04 -. "«extend»" .-> UC03
    UC05 -. "«extend»" .-> UC03
    UC06 -. "«include»" .-> UC07
    UC19 -. "«extend»" .-> UC07
    UC20 -. "«extend»" .-> UC07
    UC08 -. "«include»" .-> UC09
    UC16 -. "«include»" .-> UC09
    UC12 -. "«include»" .-> UC09
    UC12 -. "«include»" .-> UC13
    UC10 -. "«include»" .-> UC11
    UC16 -. "«extend»" .-> UC14
    UC16 -. "«extend»" .-> UC15
    UC12 -. "«include»" .-> UC01
    UC14 -. "«include»" .-> UC01
    UC15 -. "«include»" .-> UC01
    UC17 -. "«include»" .-> UC01

    classDef actor fill:#EEEDFE,stroke:#534AB7,color:#26215C,stroke-width:1px
    classDef sys fill:#FAEEDA,stroke:#854F0B,color:#412402,stroke-width:1px
    classDef uc fill:#E1F5EE,stroke:#0F6E56,color:#04342C,stroke-width:1px
    style SYS fill:none,stroke:#888780,stroke-width:1.5px,stroke-dasharray:6 4
```