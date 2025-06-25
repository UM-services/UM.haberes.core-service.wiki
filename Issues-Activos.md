# Issues Activos - Servicio de Haberes

## #55: Implementación de Adicional por Hora para Cargo Clase
**Creado:** 2025-06-25T08:56:09+00:00

**Labels:** enhancement

### Descripción

Se han realizado cambios para implementar la funcionalidad de "adicional por hora para cargo clase". Esto permite aplicar un valor adicional a las horas de ciertos cargos.

### Cambios Específicos

- **Modelo `Control`**:
  - Se ha añadido el campo `adicionalHoraCargoClase` (`Double`) para almacenar el valor del adicional.
  - Se ha actualizado el constructor en `ControlService` para incluir este nuevo campo.

- **Modelo `CargoClasePeriodo`**:
  - Se ha añadido el campo `aplicaAdicional` (`Byte`) para indicar si el adicional debe aplicarse a un período de cargo específico.
  - Se ha actualizado el constructor en `CargoClasePeriodoService` para manejar este campo.

- **Modelo `CargoClaseDetalle`**:
  - Se ha añadido el campo `aplicaAdicional` (`Byte`).
  - El constructor ha sido actualizado para recibir y asignar este valor.

- **Servicio `CargoClaseToolService`**:
  - La lógica para crear detalles de cargo (`CargoClaseDetalle`) ha sido modificada para propagar el valor de `aplicaAdicional` desde `CargoClasePeriodo`.

Estos cambios permiten una configuración más flexible de los cálculos de haberes al incluir adicionales específicos por hora para ciertos cargos.


---

