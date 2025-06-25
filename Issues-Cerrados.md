# Issues Cerrados - Servicio de Haberes

## #56: feat(haberes): implementa adicional por hora para cargo clase
**Creado:** 2025-06-25T09:13:04+00:00
**Cerrado:** 2025-06-25T09:15:42+00:00

**Milestone:** Mejoras en el proceso de liquidación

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
Closes #55


---

## #55: Implementación de Adicional por Hora para Cargo Clase
**Creado:** 2025-06-25T08:56:09+00:00
**Cerrado:** 2025-06-25T09:15:44+00:00

**Milestone:** Mejoras en el proceso de liquidación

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

## #54: Actualización de documentación y corrección de versiones en README y CHANGELOG
**Creado:** 2025-06-16T17:23:19+00:00
**Cerrado:** 2025-06-16T17:24:22+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

Este Pull Request actualiza la documentación del proyecto basándose únicamente en información verificable del código y el historial de git.\n\n- Corrige versiones en README.md según pom.xml actual\n- Actualiza CHANGELOG.md basado en commits reales del historial de git\n- Elimina información no verificable (fechas inventadas, versiones incorrectas)\n- Agrega referencias a commits reales con hashes verificables\n- Incluye nota explicativa sobre fuentes de información\n\nRelacionado a la issue #53

---

## #53: Actualización de documentación y corrección de versiones en README y CHANGELOG
**Creado:** 2025-06-16T16:16:13+00:00
**Cerrado:** 2025-06-16T17:24:23+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

# Actualización de documentación y corrección de versiones en README y CHANGELOG

## Descripción

Se han actualizado los archivos de documentación del proyecto para reflejar únicamente información verificable del código actual y el historial de git. Los cambios incluyen corrección de versiones de dependencias y actualización del changelog basado en commits reales.

## Cambios Realizados

### README.md
- **Versiones actualizadas** según pom.xml actual:
  - Java 17 → Java 21
  - Kotlin 2.1.20 → Kotlin 2.1.21  
  - Spring Boot 3.4.4 → Spring Boot 3.5.0
  - Spring Cloud 2024.0.1 → Spring Cloud 2025.0.0
  - Apache POI → Apache POI 5.4.1
  - LibrePDF → LibrePDF 2.2.1
  - PostgreSQL → MySQL 9.3.0
- **Configuración actualizada**: URL de base de datos cambiada de PostgreSQL a MySQL
- **Requisitos actualizados**: Maven 3.8.8+

### CHANGELOG.md
- **Eliminada información no verificable**:
  - Fechas inventadas (2024-03-25, 2024-02-15)
  - Versiones incorrectas de dependencias
  - Cambios no documentados en git
- **Agregada información verificable** del historial de git:
  - Commits reales con fechas exactas (2024-05-02 a 2025-05-25)
  - Referencias a issues (#51, #48, #46, etc.)
  - Cambios documentados en mensajes de commit
- **Estructura cronológica** basada en commits reales
- **Nota explicativa** indicando que está basado únicamente en información verificable

### Archivos adicionales modificados
- `pom.xml`: Verificación de versiones actuales
- `src/main/java/um/haberes/core/controller/facade/ContratadoController.java`: Cambios en el código
- `src/main/java/um/haberes/core/service/facade/ContratadoService.java`: Cambios en el código

## Commits Relacionados

- `3352f43` - feat(haberes): implementa manejo de estados docentes y optimización de código (#51)
- `330bac3` - fix: mejora en el manejo y documentación de excepciones (#48)
- `d34b2c6` - Merge pull request #52 from UM-services/51-issue-mejora-en-el-manejo-de-estados-docentes-y-optimización-de-código

## Fuentes de Información

- **pom.xml**: Versiones exactas de dependencias
- **Historial de git**: Commits reales con fechas y mensajes
- **Estructura del código**: Organización verificable del proyecto

## Labels Sugeridos

- `documentation` - Mejoras en la documentación
- `enhancement` - Actualización de funcionalidades

## Notas

- Todos los cambios están basados únicamente en información verificable
- No se han inventado fechas, versiones o cambios
- Las referencias a commits incluyen hashes reales del repositorio
- La documentación ahora refleja el estado actual del proyecto 

---

## #52: feat(haberes): implementa manejo de estados docentes y optimización d…
**Creado:** 2025-05-26T00:22:06+00:00
**Cerrado:** 2025-05-26T00:22:35+00:00

**Milestone:** Mejoras en el proceso de liquidación

**Labels:** enhancement

…e código (#51)

- Agrega campo estadoDocente en modelos CargoLiquidacion, Categoria y CategoriaPeriodo

- Optimiza código reemplazando @Autowired por inyección por constructor

- Mejora manejo de nulos con Objects.requireNonNull

- Implementa logging estructurado con Jackson

- Actualiza generación de reportes con nuevo campo estado_docente

- Mejora manejo de excepciones y mensajes de error

- Actualiza documentación en README y CHANGELOG

- Actualiza dependencias en pom.xml

Closes #51

---

## #51: Issue: Mejora en el manejo de estados docentes y optimización de código
**Creado:** 2025-05-26T00:04:05+00:00
**Cerrado:** 2025-05-26T00:22:36+00:00

**Milestone:** Mejoras en el proceso de liquidación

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

## #50: add DocenteDesignacion
**Creado:** 2025-04-06T11:04:34+00:00
**Cerrado:** 2025-04-06T11:05:31+00:00

**Milestone:** Migración de reportes a report-service

**Labels:** enhancement

Sin descripción

---

## #49: fix: mejora en el manejo y documentación de excepciones (#48) - Agreg…
**Creado:** 2025-03-29T14:36:15+00:00
**Cerrado:** 2025-03-29T14:36:53+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

…a CHANGELOG.md para seguimiento de cambios - Actualiza README.md con información detallada del proyecto - Actualiza dependencias en pom.xml - Implementa documentación mejorada de errores y excepciones - Closes #48

---

## #48: Mejora en el Manejo y Documentación de Excepciones
**Creado:** 2025-03-29T14:26:34+00:00
**Cerrado:** 2025-03-29T14:36:54+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

# Mejora en el Manejo y Documentación de Excepciones

## Descripción
El servicio de Haberes tiene múltiples excepciones personalizadas que manejan diferentes casos de error, pero carece de una documentación clara y un manejo consistente de estas excepciones. Esto puede dificultar el diagnóstico y la resolución de problemas.

## Problema
- Las excepciones actuales tienen mensajes de error básicos que no proporcionan suficiente contexto
- No hay una jerarquía clara de excepciones
- Falta documentación sobre cómo manejar cada tipo de excepción
- No hay un mecanismo centralizado para el manejo de excepciones
- Los mensajes de error no están internacionalizados

## Impacto
- Dificultad para diagnosticar problemas en producción
- Tiempo adicional en la resolución de incidencias
- Posible confusión para los desarrolladores que integran con el servicio
- Falta de consistencia en el manejo de errores

## Propuesta de Solución
1. Crear una jerarquía de excepciones:
   ```
   HaberesException (base)
   ├── BusinessException
   │   ├── LiquidacionException
   │   ├── PersonaException
   │   └── ...
   └── TechnicalException
       ├── DatabaseException
       ├── IntegrationException
       └── ...
   ```

2. Mejorar los mensajes de error:
   - Incluir códigos de error
   - Agregar contexto adicional
   - Proporcionar sugerencias de resolución

3. Implementar un manejador global de excepciones:
   ```java
   @ControllerAdvice
   public class GlobalExceptionHandler {
       // Manejo centralizado de excepciones
   }
   ```

4. Documentar cada excepción:
   - Causas comunes
   - Pasos para resolver
   - Ejemplos de uso

## Tareas
- [ ] Crear la jerarquía de excepciones
- [ ] Refactorizar las excepciones existentes
- [ ] Implementar el manejador global
- [ ] Actualizar la documentación
- [ ] Agregar pruebas unitarias
- [ ] Implementar internacionalización de mensajes

## Criterios de Aceptación
- Todas las excepciones deben seguir la nueva jerarquía
- Los mensajes de error deben ser descriptivos y útiles
- La documentación debe cubrir todos los casos de uso
- Las pruebas deben verificar el comportamiento correcto
- El código debe mantener la compatibilidad con versiones anteriores

## Impacto Técnico
- Cambios en la estructura de paquetes
- Modificaciones en los servicios existentes
- Actualización de la documentación de la API
- Posibles cambios en los clientes que consumen el servicio

## Etiquetas
- bug
- enhancement
- documentation
- technical-debt

## Prioridad
- Alta

## Estimación
- 3 días

## Asignado a
- Pendiente de asignación

---

## #47: chore(deps): actualizar Spring Boot 3.4.3 y SpringDoc 2.8.5 (#46)
**Creado:** 2025-02-28T12:15:06+00:00
**Cerrado:** 2025-02-28T12:16:32+00:00

**Labels:** enhancement

* spring-boot-starter-parent: 3.4.2 -> 3.4.3
* springdoc-openapi-starter-webmvc-ui: 2.8.4 -> 2.8.5

Closes #46

---

## #46: chore(deps): actualizar Spring Boot y SpringDoc OpenAPI
**Creado:** 2025-02-28T12:13:03+00:00
**Cerrado:** 2025-02-28T12:16:34+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

## Cambios propuestos
Actualización de dependencias críticas del framework:

### Spring Framework
- Spring Boot Parent:
  - De: 3.4.2
  - A: 3.4.3

### Documentación
- SpringDoc OpenAPI UI:
  - De: 2.8.4
  - A: 2.8.5

## Tipo de cambio
- [ ] Breaking change
- [ ] Nueva funcionalidad
- [x] Mantenimiento

## Motivación
Mantener el proyecto actualizado con las últimas versiones estables que incluyen:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

## Checklist
- [ ] Verificar compatibilidad entre versiones
- [ ] Ejecutar suite de pruebas
- [ ] Validar generación de documentación OpenAPI
- [ ] Actualizar documentación si es necesario

## Notas adicionales
Se recomienda revisar los changelogs de:
- [Spring Boot 3.4.3](https://github.com/spring-projects/spring-boot/releases)
- [SpringDoc OpenAPI 2.8.5](https://github.com/springdoc/springdoc-openapi/releases)

---

## #45: fix(docs): corregir URLs del repositorio en README (#44)
**Creado:** 2025-02-16T09:49:38+00:00
**Cerrado:** 2025-02-16T09:50:12+00:00

**Milestone:** Documentación

**Labels:** bug, documentation

* actualizar URL de documentación de API
* actualizar URL de wiki del proyecto
* actualizar URL de documentación técnica
* corregir comandos de instalación git

Closes #44

---

## #44: `fix(docs): corregir URLs en documentación del README`
**Creado:** 2025-02-16T09:48:27+00:00
**Cerrado:** 2025-02-16T09:50:14+00:00

**Milestone:** Documentación

**Labels:** bug, documentation

## Problema
Las URLs en el README apuntan a un repositorio incorrecto (`um.tesoreria.haberes.service` en lugar de `UM.haberes.core-service`).

## Cambios necesarios
Actualizar las siguientes URLs en el README:

### Documentación
- [x] Documentación de la API:
  - De: https://um-services.github.io/um.tesoreria.haberes.service
  - A: https://um-services.github.io/UM.haberes.core-service

- [x] Wiki del Proyecto:
  - De: https://github.com/UM-services/um.tesoreria.haberes.service/wiki
  - A: https://github.com/UM-services/UM.haberes.core-service/wiki

- [x] Documentación Técnica:
  - De: https://um-services.github.io/um.tesoreria.haberes.service/project-documentation
  - A: https://um-services.github.io/UM.haberes.core-service/project-documentation


## Tipo de cambio
- [ ] Breaking change
- [ ] Nueva funcionalidad
- [x] Bug fix

## Impacto
- Mejora la accesibilidad a la documentación
- Corrige enlaces rotos
- Mantiene consistencia en las referencias al repositorio

---

## #43: feat(docs): implementar GitHub Pages y documentación automática (#42)
**Creado:** 2025-02-16T09:40:42+00:00
**Cerrado:** 2025-02-16T09:41:45+00:00

**Milestone:** Documentación

**Labels:** documentation

* agregar workflow de GitHub Pages
* configurar Jekyll para docs
* implementar scripts de generación automática
* actualizar README con documentación completa
* optimizar configuración de JPA
* actualizar banner del servicio

Closes #42

---

## #42: `feat(docs): implementar GitHub Pages y documentación automática`
**Creado:** 2025-02-16T09:38:13+00:00
**Cerrado:** 2025-02-16T09:41:46+00:00

**Milestone:** Documentación

**Labels:** documentation, enhancement


### Descripción
```markdown
## Cambios propuestos
Implementación de GitHub Pages y generación automática de documentación para el proyecto, incluyendo:

### Nuevos archivos
- `.github/workflows/pages.yml`: Workflow para GitHub Pages
- `docs/_config.yml`: Configuración de Jekyll
- `docs/index.md`: Página principal de la documentación
- `scripts/`: Scripts Python para generación de documentación
  - `fetch_github_data.py`
  - `generate_docs.py`
  - `generate_wiki.py`

### Actualizaciones
- `README.md`: Documentación completa del proyecto
- `src/main/resources/banner.txt`: Banner actualizado
- `src/main/resources/bootstrap.yml`: Optimización JPA

### Características
- Generación automática de documentación
- Actualización automática de wiki
- Integración con GitHub Pages
- Documentación de API con OpenAPI/Swagger
- Seguimiento de issues y milestones

## Tipo de cambio
- [ ] Breaking change
- [x] Nueva funcionalidad
- [ ] Bug fix

## Checklist
- [ ] Configurar GitHub Pages en el repositorio
- [ ] Verificar permisos y tokens necesarios
- [ ] Probar la generación de documentación
- [ ] Validar la actualización automática de la wiki
- [ ] Actualizar la documentación existente

## Información adicional
La documentación se actualizará automáticamente con:
- Cambios en el código
- Nuevos issues
- Actualizaciones de milestones
- Push a la rama principal
```


---

## #41: chore(deps): actualizar versiones de dependencias principales (#40)
**Creado:** 2025-01-31T16:37:20+00:00
**Cerrado:** 2025-01-31T16:37:51+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** enhancement

* spring-boot-starter-parent: 3.4.1 → 3.4.2
* kotlin: 2.1.0 → 2.1.10
* mysql-connector-j: 9.1.0 → 9.2.0
* apache-poi: 5.3.0 → 5.4.0
* springdoc-openapi: 2.7.0 → 2.8.4

Closes #40

---

## #40: chore(deps): actualizar dependencias del proyecto
**Creado:** 2025-01-31T16:26:17+00:00
**Cerrado:** 2025-01-31T16:37:53+00:00

**Milestone:** Keep dependencies versions updated

**Labels:** documentation, enhancement

## Cambios propuestos
Actualización de las siguientes dependencias:

### Spring Framework y Kotlin
- ⬆️ `spring-boot-starter-parent`: 3.4.1 → 3.4.2
- ⬆️ `kotlin`: 2.1.0 → 2.1.10

### Base de datos
- ⬆️ `mysql-connector-j`: 9.1.0 → 9.2.0

### Utilidades
- ⬆️ `apache-poi`: 5.3.0 → 5.4.0
- ⬆️ `apache-poi-ooxml`: 5.3.0 → 5.4.0
- ⬆️ `springdoc-openapi-starter-webmvc-ui`: 2.7.0 → 2.8.4

## Tipo de cambio
- [ ] Breaking change (fix o feature que causaría que funcionalidades existentes no funcionen como se espera)
- [x] Mejora (cambio no disruptivo que mejora una funcionalidad existente)
- [ ] Bug fix (cambio no disruptivo que corrige un error)

## Checklist
- [ ] He realizado pruebas que comprueban mi fix
- [ ] He actualizado la documentación correspondiente

## Información adicional
Las actualizaciones propuestas incluyen las últimas versiones estables de las dependencias para mejorar la seguridad y el rendimiento del proyecto.

---

## #39: add CategoriaController and CursoFusionController and Repo
**Creado:** 2025-01-31T12:50:29+00:00
**Cerrado:** 2025-01-31T12:50:50+00:00

**Milestone:** Migración de reportes a report-service

**Labels:** enhancement

Sin descripción

---

## #38: add all TotalNovedad and TotalItem
**Creado:** 2025-01-31T12:48:06+00:00
**Cerrado:** 2025-01-31T12:48:28+00:00

**Milestone:** Migración de reportes a report-service

**Labels:** enhancement

Sin descripción

---

## #37: change TotalMensualController y CodigoPeriodo
**Creado:** 2025-01-16T10:32:44+00:00
**Cerrado:** 2025-01-16T10:32:54+00:00

Sin descripción

---

## #36: build(deps): bump spring-boot-starter-parent from 3.4.0 to 3.4.1
**Creado:** 2024-12-28T19:47:43+00:00
**Cerrado:** 2024-12-28T19:47:59+00:00

Sin descripción

---

## #35: Actualización de Spring Boot a la versión 3.4.1
**Creado:** 2024-12-28T19:35:22+00:00
**Cerrado:** 2024-12-28T19:48:00+00:00

**Labels:** enhancement

## 📦 Actualización de Spring Boot a la versión 3.4.1

### Descripción
Actualización de la versión de Spring Boot de 3.4.0 a 3.4.1 en el archivo `pom.xml`.

### Cambios realizados
- Se modificó la versión del `spring-boot-starter-parent` de `3.4.0` a `3.4.1`

### Motivación
Mantener el proyecto actualizado con la última versión de Spring Boot para beneficiarnos de:
- Correcciones de bugs
- Mejoras de seguridad
- Optimizaciones de rendimiento

### Tipo de cambio
- [x] Actualización de dependencia
- [ ] Nueva funcionalidad
- [ ] Corrección de bug
- [ ] Documentación

### Checklist
- [ ] Ejecutar suite de tests
- [ ] Verificar que la aplicación inicia correctamente
- [ ] Revisar logs en busca de errores
- [ ] Actualizar documentación si es necesario

### Referencias
- [Spring Boot 3.4.1 Release Notes](https://github.com/spring-projects/spring-boot/releases/tag/v3.4.1)

---

## #34: Ordenamiento de anotador por apellido y nombre
**Creado:** 2024-12-08T18:13:50+00:00
**Cerrado:** 2024-12-08T18:13:58+00:00

Sin descripción

---

## #33: Upgrading versions spring boot 3.4.0 - spring cloud 2024.0.0 - spring…
**Creado:** 2024-12-06T07:44:03+00:00
**Cerrado:** 2024-12-06T07:44:12+00:00

…doc 2.7.0

---

## #32: Upgrading versions
**Creado:** 2024-12-01T16:34:33+00:00
**Cerrado:** 2024-12-01T16:34:40+00:00

Sin descripción

---

## #31: Upgrading versions
**Creado:** 2024-11-13T23:58:22+00:00
**Cerrado:** 2024-11-13T23:58:31+00:00

Sin descripción

---

## #30: Upgrading versions
**Creado:** 2024-10-02T08:50:30+00:00
**Cerrado:** 2024-10-02T08:50:38+00:00

Sin descripción

---

## #29: Configuration changed
**Creado:** 2024-09-11T18:24:31+00:00
**Cerrado:** 2024-09-11T18:24:37+00:00

Sin descripción

---

## #28: Thining Dockerfile
**Creado:** 2024-09-09T07:54:14+00:00
**Cerrado:** 2024-09-09T07:54:21+00:00

Sin descripción

---

## #27: Updating maven dependencies
**Creado:** 2024-08-08T21:41:12+00:00
**Cerrado:** 2024-08-08T21:41:18+00:00

Sin descripción

---

## #26: Improving upload novedades
**Creado:** 2024-07-31T09:21:43+00:00
**Cerrado:** 2024-07-31T09:21:50+00:00

Sin descripción

---

## #25: Arreglado el cambio de cargo por falta de legajo en el código
**Creado:** 2024-07-30T18:57:29+00:00
**Cerrado:** 2024-07-30T18:57:36+00:00

Sin descripción

---

## #24: Baja novedades fixed
**Creado:** 2024-07-29T22:47:54+00:00
**Cerrado:** 2024-07-29T22:48:00+00:00

Sin descripción

---

## #23: Report cursos docentes sent to report-service
**Creado:** 2024-07-28T23:57:49+00:00
**Cerrado:** 2024-07-28T23:57:56+00:00

Sin descripción

---

## #22: Log to CursoCargoNovedadService added
**Creado:** 2024-07-27T15:37:19+00:00
**Cerrado:** 2024-07-27T15:37:26+00:00

Sin descripción

---

## #21: Adding build field to usuario entity
**Creado:** 2024-07-22T19:51:05+00:00
**Cerrado:** 2024-07-22T19:51:11+00:00

Sin descripción

---

## #20: Chequeo de errores de unos endpoints que quedaron sin el cambio de ur…
**Creado:** 2024-07-22T13:50:16+00:00
**Cerrado:** 2024-07-22T13:50:23+00:00

…l de los recursos

---

## #19: maven.yml changed
**Creado:** 2024-07-22T11:31:55+00:00
**Cerrado:** 2024-07-22T11:32:04+00:00

Sin descripción

---

## #18: Send Bono deleted
**Creado:** 2024-07-22T11:05:52+00:00
**Cerrado:** 2024-07-22T11:05:59+00:00

Sin descripción

---

## #17: Send Bono deleted
**Creado:** 2024-07-22T11:01:34+00:00
**Cerrado:** 2024-07-22T11:01:41+00:00

Sin descripción

---

## #16: Deploy name changed
**Creado:** 2024-07-22T01:02:12+00:00
**Cerrado:** 2024-07-22T01:02:19+00:00

Sin descripción

---

## #15: 2024 07 19 going to gateway
**Creado:** 2024-07-21T23:48:11+00:00
**Cerrado:** 2024-07-21T23:48:18+00:00

Sin descripción

---

## #14: Testing Caffeine
**Creado:** 2024-07-13T19:20:48+00:00
**Cerrado:** 2024-07-13T19:20:56+00:00

Sin descripción

---

## #13: Fixing few problems
**Creado:** 2024-07-13T18:58:03+00:00
**Cerrado:** 2024-07-13T18:58:11+00:00

Sin descripción

---

## #12: Fixing few problems
**Creado:** 2024-07-13T18:52:53+00:00
**Cerrado:** 2024-07-13T18:53:00+00:00

Sin descripción

---

## #11: Deleting config server
**Creado:** 2024-07-13T17:28:49+00:00
**Cerrado:** 2024-07-13T17:28:56+00:00

Sin descripción

---

## #10: Upgrade versions
**Creado:** 2024-07-06T09:08:32+00:00
**Cerrado:** 2024-07-06T09:08:40+00:00

Sin descripción

---

## #9: Eliminación de crystal en módulo de novedades
**Creado:** 2024-06-20T01:11:49+00:00
**Cerrado:** 2024-06-20T01:12:00+00:00

Sin descripción

---

## #8: Agregado de módulo para secretarios
**Creado:** 2024-06-18T01:03:32+00:00
**Cerrado:** 2024-06-18T01:03:40+00:00

Sin descripción

---

## #7: Corrección del DTO de Contratados
**Creado:** 2024-06-08T22:57:29+00:00
**Cerrado:** 2024-06-08T22:57:39+00:00

Sin descripción

---

## #6: Agregado de liquidacion de adicional carga horaria para la carrera de…
**Creado:** 2024-05-30T23:18:10+00:00
**Cerrado:** 2024-05-30T23:18:23+00:00

… corredor en Rio 4

---

## #5: Sheet contratados added
**Creado:** 2024-05-27T00:25:46+00:00
**Cerrado:** 2024-05-27T00:25:52+00:00

Sin descripción

---

## #4: Chequeo de inasistencias de ETEC para bono de sueldo
**Creado:** 2024-05-02T22:17:50+00:00
**Cerrado:** 2024-05-02T22:17:55+00:00

Sin descripción

---

## #3: Porcentaje Imputado added to Importado Aporte View
**Creado:** 2024-04-15T23:20:49+00:00
**Cerrado:** 2024-04-15T23:20:55+00:00

Sin descripción

---

## #2: Haberes Service migration
**Creado:** 2024-04-14T15:30:53+00:00
**Cerrado:** 2024-04-14T15:31:03+00:00

Sin descripción

---

## #1: Create maven.yml
**Creado:** 2022-12-26T23:56:23+00:00
**Cerrado:** 2022-12-26T23:56:28+00:00

Sin descripción

---

