# 🛠️ Arquitectura Técnica

## 1. Diagrama Entidad-Relación (ERD)

Estructura de datos implementada, mostrando la herencia y las relaciones.

```mermaid
erDiagram
    RES_PARTNER ||--o{ DEALER_VEHICLE : "Mecánico Asignado"
    
    RES_PARTNER {
        int id PK
        string name
        boolean is_mechanic "New (Inherit)"
        string specialty "New (Inherit)"
    }

    DEALER_VEHICLE {
        int id PK
        string name "Computed"
        string license_plate
        string brand
        string model
        int year
        selection state
        monetary price
        many2one mechanic_id FK
    }
```
## 2. Diccionario de Datos

Detalle técnico de los campos y modelos implementados.

### 🚙 Modelo: `dealer.vehicle`
**Descripción:** Representa el inventario de automóviles del concesionario.

| Campo Técnico | Tipo de Dato | Atributos | Descripción Funcional |
| :--- | :--- | :--- | :--- |
| `name` | `Char` | `compute` | Nombre generado: "Marca Modelo [Placa]". |
| `license_plate` | `Char` | `required` | Matrícula única del vehículo. |
| `brand` | `Char` | `required` | Marca del fabricante (ej. Toyota). |
| `model` | `Char` | `required` | Modelo del vehículo (ej. Corolla). |
| `year` | `Integer` | `default=2024` | Año de fabricación (Validación: >1980). |
| `mileage` | `Integer` | - | Kilometraje actual del vehículo. |
| `price` | `Monetary` | - | Precio de venta al público. |
| `state` | `Selection` | `tracking=True` | Estado del ciclo de venta (Nuevo, Disponible, etc). |
| `mechanic_id` | `Many2one` | `domain` | Relación con `res.partner` (Solo Mecánicos). |

### 👤 Modelo: `res.partner` (Herencia)
**Descripción:** Extensión del modelo nativo de Contactos para gestión de staff técnico.

| Campo Técnico | Tipo de Dato | Descripción Funcional |
| :--- | :--- | :--- |
| `is_mechanic` | `Boolean` | Casilla de verificación para identificar al personal técnico. |
| `specialty` | `Char` | Especialidad técnica (Solo visible si es mecánico). |