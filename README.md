# Pruebas Unitarias Automatizadas - Intranet UNSCH

## Descripción
Este proyecto implementa una suite de pruebas unitarias automatizadas para los módulos críticos de la Intranet de la Universidad Nacional de San Cristóbal de Huamanga (UNSCH). Se ha desarrollado aplicando estrictamente la metodología **TDD (Test Driven Development)**: Red -> Green -> Refactor.

Se validan las reglas de negocio de los siguientes módulos:
* **Módulo I:** Matrícula en Línea (Límites de créditos y cruces de horario).
* **Módulo II:** Consulta de Notas.
* **Módulo III:** Pagos y Tesorería (Gestión de morosidad).
* **Módulos IV y V:** Historial Académico y Descarga de Documentos Oficiales.

## Tecnologías Utilizadas
* **Entorno:** Node.js v20 LTS
* **Framework de Testing:** Jest 30.x
* **Lenguaje:** JavaScript ES6

## Instalación

Sigue estos pasos en tu terminal para configurar y probar el proyecto localmente:

1. **Clonar este repositorio:** Ejecuta `git clone <URL_DEL_REPOSITORIO>` para descargar el código.
2. **Ingresar al directorio del proyecto:** Usa el comando `cd intranet-unsch-tdd` para navegar a la carpeta.
3. **Instalar las dependencias:** Ejecuta `npm install` para que Node.js descargue Jest y las herramientas necesarias.
4. **Ejecutar las pruebas (Una sola vez):** Escribe `npm test` para correr toda la suite de validaciones y ver el reporte de resultados.
5. **Ejecutar las pruebas (Modo Desarrollo):** Si vas a modificar el código, usa `npm run test:watch` para que Jest se quede escuchando y evalúe las pruebas automáticamente al guardar.

## Evidencia de Ejecución (Casos de Prueba)

Al ejecutar el paso 4, visualizarás en consola que todos los criterios han sido cubiertos exitosamente:

```text
 PASS  tests/intranet.test.js
  Módulo I: Matrícula en Línea
    √ TC-MAT-001: Matrícula exitosa al límite exacto de 22 créditos (1 ms)
    √ TC-MAT-002: Rechazo de matrícula por exceso de créditos (1 ms)
    √ TC-MAT-011: Bloqueo de matrícula por cruce de horarios
  Módulo II: Consulta de Notas
    √ TC-NOT-003: Visualización correcta de notas del semestre activo (1 ms)
    √ TC-NOT-004: Rechazo de consulta en semestre sin registro de notas
  Módulo III: Pagos / Tesorería
    √ TC-PAG-005: Consulta de estado sin deudas pendientes (Solvente)
    √ TC-PAG-006: Alerta visible por deuda pendiente en semestre activo (1 ms)
  Módulos IV y V: Historial y Documentos
    √ TC-PAG-012: Bloqueo de solicitud de constancia por deuda activa > S/ 50.00
    √ TC-HIS-008: Intento de descarga con sesión expirada
    √ TC-DOC-010: Intento de descarga en periodo sin matrícula

Test Suites: 1 passed, 1 total
Tests:       10 passed, 10 total
Snapshots:   0 total
Time:        0.689 s, estimated 1 s
Ran all test suites.