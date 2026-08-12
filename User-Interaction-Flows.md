​​```mermaid
flowchart TD

    subgraph F1["Flujo 1 · Administrador procesa un documento nuevo"]
        A1([Login como Coltebienes]) --> A2[Panel de expedientes]
        A2 --> A3[Radicar documentos<br/>carga por lote]
        A3 --> A4{Sistema clasifica<br/>automáticamente}
        A4 -->|Confianza alta| A6[Documento radicado<br/>y archivado en el expediente]
        A4 -->|Confianza baja| A5[Validación manual mínima]
        A5 --> A6
    end

    subgraph F2["Flujo 2 · Cliente consulta y renueva un documento"]
        B1([Login como Cliente]) --> B2[Portal Inicio]
        B2 --> B3[Ve estado de sus documentos<br/>vigente / por vencer / vencido]
        B3 --> B4[Clic en documento específico]
        B4 --> B5{Acción}
        B5 -->|Renovar| B6[Carga nuevo documento]
        B5 -->|Descargar| B7[Descarga documento]
        B6 --> B8[Queda pendiente de<br/>validación por Coltebienes]
    end

    subgraph F3["Flujo 3 · Tercero radica un documento sin cuenta"]
        C1([Accede al Portal externo]) --> C2[Ingresa número de contrato]
        C2 --> C3[Selecciona tipo de documento]
        C3 --> C4[Carga el archivo]
        C4 --> C5[Recibe número de radicado<br/>de confirmación]
    end

    A6 -.->|Coltebienes puede validar<br/>documentos del cliente| B8
​```
