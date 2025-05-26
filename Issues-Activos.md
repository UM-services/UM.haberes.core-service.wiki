# Issues Activos - Servicio de Haberes

## #51: Issue: Mejora en el manejo de estados docentes y optimización de código
**Creado:** 2025-05-26T00:04:05+00:00

**Milestone:** Documentación

**Labels:** documentation, enhancement

# Issue: Mejora en el manejo de estados docentes y optimización de código

## Descripción
Se requiere implementar mejoras en el manejo de estados docentes y optimizar el código existente para mejorar la mantenibilidad y rendimiento del servicio de haberes.

## Problemas Identificados
1. **Manejo de Estados Docentes**
   - Falta de un campo específico para el estado docente en los modelos
   - Inconsistencia en el cálculo de liquidaciones para docentes
   - Necesidad de mejorar el tracking de estados docentes en reportes

2. **Optimización de Código**
   - Uso excesivo de anotaciones @Autowired
   - Manejo ineficiente de excepciones
   - Logging no estructurado
   - Código repetitivo en la creación de objetos
   - Falta de validaciones de nulos

3. **Mejoras en Reportes**
   - Errores en la generación de planillas no son manejados adecuadamente
   - Falta de estructura en los logs de errores
   - Necesidad de mejorar la serialización JSON para logs

## Cambios Propuestos

### 1. Modelos y Entidades
- [x] Agregar campo `estadoDocente` a `CargoLiquidacion`
- [x] Agregar campo `estadoDocente` a `Categoria`
- [x] Agregar campo `estadoDocente` a `CategoriaPeriodo`
- [x] Actualizar `CargoLiquidacionVersion` con el nuevo campo

### 2. Optimización de Código
- [x] Reemplazar @Autowired por inyección de dependencias por constructor
- [x] Implementar mejor manejo de nulos con Objects.requireNonNull
- [x] Mejorar el logging con mensajes estructurados
- [x] Optimizar streams usando method references
- [x] Implementar mejor manejo de excepciones

### 3. Mejoras en Reportes
- [x] Agregar columna estado_docente en reportes de categorías
- [x] Mejorar el manejo de errores en generación de planillas
- [x] Implementar logging JSON para mejor trazabilidad
- [x] Actualizar la lógica de cálculo de liquidaciones

## Impacto
- Mejora en la precisión del cálculo de haberes docentes
- Mayor robustez en el manejo de errores
- Mejor trazabilidad de operaciones
- Código más mantenible y eficiente
- Mejor experiencia en la generación de reportes

## Criterios de Aceptación
1. Todos los modelos deben incluir el campo estadoDocente
2. Los cálculos de liquidación deben considerar el estado docente
3. Los reportes deben mostrar el estado docente correctamente
4. El código debe seguir las mejores prácticas de Java/Kotlin
5. Los logs deben ser estructurados y útiles para debugging
6. Las pruebas unitarias deben cubrir los nuevos cambios

## Dependencias
- Spring Boot 3.4.4
- Spring Cloud 2024.0.1
- Jackson para serialización JSON
- Apache POI para reportes

## Estimación
- Complejidad: Media
- Tiempo estimado: 3 días
- Prioridad: Alta

## Labels
- enhancement
- optimization
- documentation
- technical-debt

## Asignado a
Pendiente de asignación

## Relacionado con
- PR #50 (DocenteDesignacion)
- PR #49 (mejora en manejo de excepciones)
- Issue #48 (mejora en documentación de excepciones)

---

