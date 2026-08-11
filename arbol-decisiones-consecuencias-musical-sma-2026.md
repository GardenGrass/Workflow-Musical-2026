# Árbol de Decisiones con Consecuencias — Musical SMA 2026

```mermaid
flowchart TD

    %% ===================== INGRESOS QUE ALIMENTAN EL PRESUPUESTO =====================
    subgraph ING["💰 INGRESOS QUE DEFINEN EL 'PRESUPUESTO REAL'"]
        direction TB
        ING1["Venta de entradas<br/>CDP ($8.500) o EPM<br/>(Preventa $9.000, despues $11.000)"]
        ING2A{"D9: ¿Cupos Auspicios<br/>M y A cerrados?"}
        ING2S["Consecuencia: se actualiza<br/>el ingreso proyectado al alza"]
        ING2N["Consecuencia: gestión continúa<br/>en paralelo, NO bloquea<br/>el resto del proceso"]
        ING3["Parte de cuotas de actores<br/>asignada al Montaje"]
        ING2A -->|"Sí"| ING2S
        ING2A -->|"No"| ING2N
        ING1 --> ING4
        ING2S --> ING4
        ING2N -.->|"aporta menos<br/>de lo esperado"| ING4
        ING3 --> ING4
        ING4["PRESUPUESTO REAL DISPONIBLE<br/>(~$22-25M estimado)"]
    end

    %% ===================== DECISIÓN 1: CENTRO DE PADRES =====================
    ING4 --> D1
    D1{"D1: Centro de Padres,<br/>¿acepta el presupuesto real<br/>o exige bajar a ~$16M?"}

    D1 -->|"ACEPTA presupuesto real"| ALC1["Consecuencia: alcance completo<br/>del montaje se mantiene<br/>sin recortes"]
    D1 -->|"EXIGE recorte a $16M"| D2

    D2{"D2: EPM exige que el CDP<br/>especifique QUÉ ítems eliminar<br/>(no solo el monto)"}
    D2 -->|"CDP especifica<br/>ítems concretos"| ALC2["Consecuencia: alcance recortado<br/>y definido; responsabilidad del<br/>resultado es COMPARTIDA<br/>con el Centro de Padres"]
    D2 -->|"CDP NO especifica /<br/>respuesta ambigua"| BLQ1

    BLQ1["🛑 CONSECUENCIA:<br/>EL PROYECTO SE ESTANCA.<br/>No se puede avanzar en ningún<br/>ítem hasta tener respuesta<br/>concreta del Centro de Padres"]
    BLQ1 -.->|"se reitera la solicitud"| D2

    ALC1 --> ALCANCE
    ALC2 --> ALCANCE
    ALCANCE(["ALCANCE DEL MONTAJE DEFINIDO"])

    %% ===================== DECISIONES DERIVADAS DEL ALCANCE =====================
    ALCANCE --> D5
    ALCANCE --> D7
    ALCANCE --> D8
    ALCANCE --> D3
    ALCANCE --> D11

    subgraph PROY["🎥 PROYECCIÓN"]
        direction TB
        D5{"D5: ¿Se mantiene<br/>proyección en vivo?"}
        D5S["Consecuencia: se mantiene,<br/>PERO queda pendiente un tema<br/>de gestión aparte —<br/>la capacidad interna actual<br/>de generar imágenes de<br/>calidad suficiente (no resuelto)"]
        D5N["Consecuencia: ítem eliminado<br/>del presupuesto del montaje"]
        D5 -->|"Sí"| D5S
        D5 -->|"No"| D5N
    end

    subgraph MUS["🎵 MÚSICA"]
        direction TB
        D7{"D7: ¿Se mantiene<br/>banda en vivo?"}
        D7S["Consecuencia: se mantienen<br/>músicos en vivo (mayor costo,<br/>mayor calidad en directo)"]
        D7N["Consecuencia: se contrata un<br/>productor externo para grabar<br/>y editar las canciones<br/>(costo distinto a evaluar)"]
        D7 -->|"Sí"| D7S
        D7 -->|"No"| D7N
    end

    subgraph ESC["🪵 ESCENOGRAFÍA"]
        direction TB
        D8{"D8: ¿Raimundo adapta su<br/>diseño al inventario<br/>disponible del EPM?"}
        D8S["Consecuencia: escenografía<br/>cerrada, sin costo adicional"]
        D8N["Se evalúa el costo adicional<br/>de construir/adaptar piezas nuevas"]
        D8R["🛑 CONSECUENCIA: se RECHAZA<br/>automáticamente cualquier<br/>costo adicional, SIN EXCEPCIÓN"]
        D8 -->|"Sí"| D8S
        D8 -->|"No"| D8N
        D8N --> D8R
        D8R -->|"Raimundo debe<br/>adaptarse igual"| D8S
    end

    subgraph VES["👗 VESTUARIO"]
        direction TB
        D3{"D3: ¿Se recibió la<br/>cotización de la vestuarista?"}
        D3S["Consecuencia: costo real de<br/>vestuario se incorpora al<br/>presupuesto total del montaje"]
        D3N["🛑 CONSECUENCIA: BLOQUEO —<br/>no se puede calcular ni cerrar<br/>el presupuesto total del<br/>montaje sin este dato"]
        D3 -->|"Sí"| D3S
        D3 -->|"No"| D3N
    end

    subgraph COREO["🎭 COREOGRAFÍA Y ELENCO"]
        direction TB
        D11{"D11: ¿Hay coros<br/>disponibles para<br/>las canciones?"}
        D11S["Consecuencia: se mantiene<br/>la coreografía original<br/>con coro completo"]
        D11N["Consecuencia: se reduce/adapta<br/>la coreografía a la cantidad<br/>de gente efectivamente<br/>disponible en escena"]
        D11 -->|"Sí"| D11S
        D11 -->|"No"| D11N
    end

    %% ===================== CONVERGEN EN CIERRE CON PRODUCTORA =====================
    D5S --> D_COT
    D5N --> D_COT
    D7S --> D_COT
    D7N --> D_COT
    D8S --> D_COT
    D3S --> D_COT
    D3N -.->|"mientras no se resuelva,<br/>impide cerrar con certeza"| D_COT
    D11S --> D_COT
    D11N --> D_COT

    subgraph MONT["🎬 CIERRE CON PRODUCTORA DE MONTAJE"]
        direction TB
        D_COT["3 cotizaciones disponibles:<br/>$50M / $40M / $22M+IVA<br/>(similar al costo real 2025)"]
        D_COT --> D4
        D4{"D4: ¿Se logra cerrar<br/>contrato antes de que<br/>venzan las 10 semanas?"}
        D4S["Consecuencia: contrato firmado.<br/>Se puede coordinar marcaje de<br/>escenario y tarimas con Raimundo"]
        D4N["🛑 CONSECUENCIA: se pierde<br/>disponibilidad de fecha con<br/>las 3 productoras que cotizaron.<br/>Riesgo real de quedar sin evento"]
        D4 -->|"Sí"| D4S
        D4 -->|"No"| D4N
    end

    D4S --> FINAL(["Montaje 2026: presupuesto,<br/>alcance y proveedor<br/>cerrados y definidos"])

    classDef bloqueo fill:#fde2e2,stroke:#c0392b,stroke-width:2px,color:#7a1f1f
    classDef decision fill:#fff3cd,stroke:#b8860b,stroke-width:1.5px
    classDef consecuencia fill:#e8f0fe,stroke:#2c5aa0,stroke-width:1px
    classDef consecuenciaOk fill:#d4edda,stroke:#2e7d32,stroke-width:1px
    classDef pendiente fill:#f5eef8,stroke:#6c3483,stroke-width:1.5px,stroke-dasharray: 4 3
    classDef final fill:#d4edda,stroke:#2e7d32,stroke-width:2px

    class BLQ1,D3N,D4N,D8R bloqueo
    class D1,D2,D5,D7,D8,D3,D11,D4,ING2A decision
    class ALC1,ALC2,D5N,D7S,D7N,D8S,D3S,D11S,D11N,D4S,ING2S,ING2N consecuencia
    class D5S pendiente
    class FINAL final
```
