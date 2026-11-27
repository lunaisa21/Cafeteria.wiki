flowchart LR
    Cliente([Cliente])
    Mesero([Mesero])
    Cocina([Cocina])
    Cajero([Cajero])
    Admin([Administrador])
    Tiempo([Reloj Sistema])

    subgraph Sistema[Sistema de Gestion de Restaurante]
        UC01[CU01: Ver menu - RQ01, RNF01, RNF02]
        UC02[CU02: Configurar preferencias - RQ03]
        UC03[CU03: Registrar pedido - RQ05]
        UC04[CU04: Agregar adiciones - RQ02]
        UC05[CU05: Actualizar precio y detalle - RQ07]
        UC06[CU06: Cambiar estado pedido - RQ05]
        UC07[CU07: Cancelar pedido - RF10]
        UC08[CU08: Notificar estado - RQ08, RNF05]
        UC09[CU09: Descontar inventario - RF11]
        UC10[CU10: Ocultar sin stock - RF13]
        UC11[CU11: Alerta stock minimo - RNF05]
        UC12[CU12: Cierre de caja - RQ06]
        UC13[CU13: Reporte de ventas - RQ06, RF09]
        UC14[CU14: Autenticar admin - RNF03]
        UC15[CU15: Gestionar promociones - RQ04]
        UC16[CU16: Gestionar stock - RF12]
        UC17[CU17: Eliminar registros - RF10]
        UC18[CU18: Confirmar accion - RF10]
    end

    Cliente --> UC01
    Cliente --> UC02

    Mesero --> UC01
    Mesero --> UC03
    Mesero --> UC06
    Mesero --> UC07

    Cocina --> UC06
    Cocina -.-> UC08

    Cajero --> UC06
    Cajero --> UC12
    Cajero -.-> UC08
    Mesero -.-> UC08

    Admin --> UC15
    Admin --> UC16
    Admin --> UC17
    Admin -.-> UC11

    Tiempo --> UC15

    UC04 -.->|extend| UC03
    UC04 -.->|include| UC05
    UC03 -.->|include| UC09
    UC09 -.->|extend| UC10
    UC09 -.->|extend| UC11
    UC06 -.->|include| UC08
    UC07 -.->|include| UC18
    UC12 -.->|include| UC18
    UC17 -.->|include| UC18
    UC12 -.->|include| UC13
    UC15 -.->|include| UC14
    UC16 -.->|include| UC14
    UC17 -.->|include| UC14
    UC16 -.->|extend| UC10