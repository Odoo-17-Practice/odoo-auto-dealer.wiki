# 📋 Requerimientos del Negocio

## Alcance del Proyecto
Sistema para la gestión de compra-venta de autos usados y asignación básica de revisiones técnicas.

## Requerimientos Funcionales (RF)

| ID | Área | Requerimiento | Solución Técnica |
| :--- | :--- | :--- | :--- |
| **RF-01** | Inventario | **Ficha de Vehículo** | Registro de Marca, Modelo, Año y Kilometraje. |
| **RF-02** | Calidad | **Validación de Año** | Constraint SQL que impide registrar autos anteriores a 1980. |
| **RF-03** | Procesos | **Control de Estados** | Barra de estado (StatusBar) interactiva: *Nuevo -> Disponible -> Vendido*. |
| **RF-04** | Staff | **Gestión de Mecánicos** | Herencia de `res.partner` para añadir flag `is_mechanic`. |
| **RF-05** | Servicio | **Asignación Técnica** | Filtro de dominio en el vehículo para asignar solo partners que sean mecánicos. |