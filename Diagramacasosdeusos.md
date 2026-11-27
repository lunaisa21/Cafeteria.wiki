# Diagrama de Casos de Uso – Sistema de Gestión de Restaurante

```mermaid
flowchart LR
    %% ===== ACTORES =====
    MES(["👤 Mesero"])
    COC(["👤 Cocina"])
    CAJ(["👤 Cajero"])
    ADM(["👤 Administrador"])
    INV(["👤 Encargado de inventario"])

    %% ===== SISTEMA =====
    subgraph SIS["Sistema de Gestión de Restaurante"]
        direction TB
        UC01(["Consultar menú"])
        UC02(["Registrar pedido"])
        UC03(["Agregar adiciones a bebidas y platos"])
        UC04(["Recalcular precio y descripción del pedido"])
        UC05(["Actualizar estado del pedido"])
        UC06(["Notificar cambio de estado"])
        UC07(["Cancelar pedido"])
        UC08(["Configurar menú"])
        UC09(["Gestionar promociones"])
        UC10(["Realizar cierre de caja"])
        UC11(["Generar reporte de ventas del día"])
        UC12(["Solicitar confirmación"])
        UC13(["Descontar inventario automáticamente"])
        UC14(["Gestionar stock de productos"])
        UC15(["Ocultar ítems sin stock del menú"])
        UC16(["Alertar stock mínimo"])
        UC17(["Autenticar usuario"])
    end

    %% ===== ACTORES -> CASOS DE USO =====
    MES --- UC01
    MES --- UC02
    MES --- UC03
    MES --- UC05
    MES --- UC07
    MES --- UC06

    COC --- UC05
    COC --- UC06

    CAJ --- UC02
    CAJ --- UC05
    CAJ --- UC06
    CAJ --- UC10

    ADM --- UC08
    ADM --- UC09
    ADM --- UC14
    ADM --- UC10

    INV --- UC14
    INV --- UC16

    %% ===== INCLUDE =====
    UC03 -.->|"«include»"| UC04
    UC05 -.->|"«include»"| UC06
    UC02 -.->|"«include»"| UC13
    UC10 -.->|"«include»"| UC11
    UC10 -.->|"«include»"| UC12
    UC07 -.->|"«include»"| UC12
    UC08 -.->|"«include»"| UC17
    UC09 -.->|"«include»"| UC17
    UC14 -.->|"«include»"| UC17
    UC10 -.->|"«include»"| UC17

    %% ===== EXTEND =====
    UC09 -.->|"«extend»"| UC12
    UC15 -.->|"«extend»"| UC01
    UC16 -.->|"«extend»"| UC14
    UC15 -.->|"«extend»"| UC14
```