# Issues Activos - Servicio de Haberes

## #53: Actualización de documentación y corrección de versiones en README y CHANGELOG
**Creado:** 2025-06-16T16:16:13+00:00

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

