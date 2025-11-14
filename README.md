```mermaid
sequenceDiagram
    autonumber
    participant Cliente
    participant Servidor

    Cliente->>Servidor: Enviar REQUEST {operación, operandos}
    Servidor-->>Cliente: Confirmación de recepción (opcional)

    Servidor->>Servidor: Validar datos de entrada
    Servidor->>Servidor: Ejecutar cálculo<br/>(aritmético, trigonométrico, financiero...)

    Servidor-->>Cliente: Enviar RESPONSE {resultado, estado}

    Cliente->>Cliente: Mostrar resultado al usuario
```
