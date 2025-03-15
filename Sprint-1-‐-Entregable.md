# 📌 **Sprint 1 - Entregable**  
---

## 🏗 **1.1 Actualización de la Arquitectura**  
- Descripción de los cambios realizados en la arquitectura respecto al sprint anterior.  
- Diagramas actualizados (si aplica).  
- Justificación de los cambios.  

---

## 📋 **1.2 Backlog**  
- **Estado actual del backlog:**

![image](https://github.com/user-attachments/assets/58d38db0-97f0-4c95-a683-32607e33d9d0)
  
- **Historias de usuario cerradas en este sprint.**

Para este sprint se buscó realizar todas las historias de usuario planeadas para entrega, sin embargo, algunos criterios de aceptación no han sido completados para ciertas HU, a continuación se muestran las historias de usuario definidas para este sprint: 

<html>
<body>
<!--StartFragment-->
<html><head></head><body>
<hr>
<h2><strong>📌 Sprint 1</strong></h2>

<h3><strong>📌 Épica: Gestión y Carga de Datos Presupuestarios</strong></h3>
<p>💼 <strong>Objetivo:</strong> Facilitar la carga, visualización y análisis de información presupuestaria.</p>

<table>
<thead>
<tr>
<th>Historia de Usuario</th>
<th>Responsable</th>
<th>Criterios de Aceptación</th>
<th>Tareas Necesarias</th>
<th>Estimación de Esfuerzo</th>
</tr>
</thead>
<tbody>
<tr>
<td>HU-001: Subida de archivos con información presupuestaria histórica</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- Permitir la carga de archivos en formato `.xlsx` o `.xls`.<br>- Validar los datos antes de almacenarlos.<br>- Generar errores en caso de inconsistencias.<br>- Almacenar correctamente Año, Q, EVC, Monto y Comentarios.</td>
<td>1. Implementar carga de archivos.<br>2. Validar estructura de datos.<br>3. Guardar información en BD.</td>
<td>5 puntos</td>
</tr>
<tr>
<td>HU-011: Historial de archivos cargados</td>
<td>David Grisales (dgrisalesp)</td>
<td>- Vista con historial de archivos subidos.<br>- Mostrar fecha, hora y usuario que realizó la carga.</td>
<td>1. Implementar base de datos para historial.<br>2. Diseñar UI de historial de archivos.<br>3. Filtrar por usuario y fecha.</td>
<td>3 puntos</td>
</tr>
<tr>
<td>HU-005: Visualización de tendencias de asignación presupuestaria y gastos históricos</td>
<td>Juan Diego Llorente (jdllorento)</td>
<td>- Generar reportes históricos de asignación vs gasto.<br>- Mostrar tendencias de EVCs y proveedores.<br>- Exportar reportes en Excel/PDF.</td>
<td>1. Implementar cálculos de tendencias.<br>2. Diseñar gráficos e indicadores.<br>3. Integrar exportación de reportes.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HUNF-005: Manejo de información</td>
<td>Juan Esteban García (Juanstevan1)</td>
<td>- Implementar herramientas de análisis con indicadores de eficiencia.<br>- Generar reportes visuales para facilitar la toma de decisiones.</td>
<td>1. Definir métricas clave.<br>2. Implementar dashboards visuales.<br>3. Configurar filtros avanzados.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HUNF-002: Usabilidad</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- La interfaz debe ser clara y amigable.<br>- Implementar sidebar, header y footer.<br>- El tiempo de carga no debe superar 5 segundos.</td>
<td>1. Diseñar layout base.<br>2. Optimizar carga de componentes.<br>3. Realizar pruebas de rendimiento.</td>
<td>4 puntos</td>
</tr>
</tbody>
</table>

<hr>

<h3><strong>📌 Épica: Gestión de Proveedores y Comparación de Costos</strong></h3>
<p>💼 <strong>Objetivo:</strong> Administrar proveedores y optimizar costos de contratación.</p>

<table>
<thead>
<tr>
<th>Historia de Usuario</th>
<th>Responsable</th>
<th>Criterios de Aceptación</th>
<th>Tareas Necesarias</th>
<th>Estimación de Esfuerzo</th>
</tr>
</thead>
<tbody>
<tr>
<td>HU-002: Comparación de costos de proveedores</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- Registrar y actualizar información de proveedores.<br>- Comparar precios entre distintos proveedores.<br>- Filtrar por rol, proveedor y país.</td>
<td>1. Diseñar formulario de proveedores.<br>2. Implementar comparación de costos.<br>3. Integrar alertas automáticas.</td>
<td>5 puntos</td>
</tr>
<tr>
<td>HU-008: Registro de proveedores</td>
<td>Juan Esteban García (Juanstevan1)</td>
<td>- Permitir agregar, actualizar y eliminar proveedores.<br>- Validar duplicados.<br>- Registrar historial de costos.</td>
<td>1. Implementar CRUD de proveedores.<br>2. Validar datos.<br>3. Diseñar UI de gestión.</td>
<td>4 puntos</td>
</tr>
<tr>
<td>HU-007: Gestión centralizada de documentos</td>
<td>Juan Diego Llorente (jdllorento)</td>
<td>- Sección para almacenar y visualizar documentos.<br>- Validación de formatos.<br>- Permitir eliminación y actualización.</td>
<td>1. Implementar módulo de documentos.<br>2. Crear validación de archivos.<br>3. Diseñar UI.</td>
<td>4 puntos</td>
</tr>
<tr>
<td>HU-009: Registro de usuario en la plataforma</td>
<td>David Grisales (dgrisalesp)</td>
<td>- Formulario de registro con nombre, correo y contraseña.<br>- Validación de duplicados.<br>- Seguridad en contraseña.</td>
<td>1. Crear formulario de registro.<br>2. Implementar autenticación.<br>3. Diseñar flujo de validación.</td>
<td>4 puntos</td>
</tr>
<tr>
<td>HU-013: Inicio de sesión en la plataforma</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- Formulario con correo y contraseña.<br>- Mensajes de error en fallos.<br>- Redirección al dashboard.</td>
<td>1. Implementar autenticación.<br>2. Diseñar UI de login.<br>3. Configurar redirección.</td>
<td>3 puntos</td>
</tr>
<tr>
<td>HUNF-001: Seguridad</td>
<td>Juan Diego Llorente (jdllorento)</td>
<td>- Cifrado de datos sensibles.<br>- Configuración de red privada.</td>
<td>1. Implementar cifrado de BD.<br>2. Configurar firewall.<br>3. Realizar pruebas de seguridad.</td>
<td>5 puntos</td>
</tr>
</tbody>
</table>

<hr>
</body>
</html>



- Historias de usuario pendientes para el siguiente sprint.  

Para el próximo sprint se busca finalizar con criterios de aceptación pendientes de algunas historias de usuario del sprint 1, y se tienen pendientes las siguientes historias de usuario: 

## **4. Sprint Backlog - Sprint 2**

<html>
<body>
<!--StartFragment-->
<html><head></head><body>
<hr>
<h2><strong>📌 Sprint 2</strong></h2>

<h3><strong>📌 Épica: Administración de Roles y Estructura de Personal</strong></h3>
<p>💼 <strong>Objetivo:</strong> Definir roles dentro de las EVCs, mejorar la administración y gestión de asignaciones presupuestales.</p>

<table>
<thead>
<tr>
<th>Historia de Usuario</th>
<th>Responsable</th>
<th>Criterios de Aceptación</th>
<th>Tareas Necesarias</th>
<th>Estimación de Esfuerzo</th>
</tr>
</thead>
<tbody>
<tr>
<td>HU-006: Creación y modificación de roles dentro de cada EVC</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- Permitir definir y modificar roles dentro de las EVCs.<br>- Asegurar estructura clara y distribución correcta del presupuesto.</td>
<td>1. Diseñar base de datos de roles.<br>2. Implementar CRUD de roles.<br>3. Agregar validaciones de permisos.</td>
<td>5 puntos</td>
</tr>
<tr>
<td>HU-010: Organización jerárquica de los grupos de personal</td>
<td>Juan Diego Llorente (jdllorento)</td>
<td>- Vista con entornos de trabajo.<br>- Visualización de EVCs dentro de cada entorno.<br>- Listado de empleados por EVC.</td>
<td>1. Diseñar estructura jerárquica.<br>2. Implementar navegación entre niveles.<br>3. Desarrollar UI visual.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HU-015: Agregar fechas de inicio y fin a la contratación de roles de proveedores</td>
<td>Juan Esteban García (Juanstevan1)</td>
<td>- Agregar campo de fecha de inicio y fin en la BD.<br>- Implementar lógica para calcular fecha fin.</td>
<td>1. Modificar base de datos.<br>2. Implementar cálculo automático.<br>3. Actualizar UI de contratos.</td>
<td>4 puntos</td>
</tr>
<tr>
<td>HU-016: Cambio de estado de EVC a "Cancelada" por administradores</td>
<td>David Grisales (dgrisalesp)</td>
<td>- Botón en la UI para cambiar estado a "Cancelada".<br>- Solo el administrador puede realizar cambios.<br>- Requiere confirmación de contraseña.</td>
<td>1. Agregar campo de estado en BD.<br>2. Implementar lógica de permisos.<br>3. Diseñar flujo de confirmación.</td>
<td>5 puntos</td>
</tr>
<tr>
<td>HU-017: Implementación de un sistema de notificaciones</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- Notificaciones en email y dentro de la plataforma.<br>- Alertas configurables según tipo de usuario.</td>
<td>1. Implementar módulo de notificaciones.<br>2. Configurar eventos de alerta.<br>3. Integrar con correo.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HU-018: Garantizar la disponibilidad del sistema</td>
<td>Juan Esteban García (Juanstevan1)</td>
<td>- Disponibilidad mínima del 99.5%.<br>- Implementación de monitoreo.<br>- Estrategia de recuperación ante fallos.</td>
<td>1. Configurar hosting.<br>2. Implementar herramientas de monitoreo.<br>3. Definir estrategia de recuperación.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HU-020: Lectura de documentos con OCR para registro de presupuesto</td>
<td>David Grisales (dgrisalesp)</td>
<td>- Cargar documentos PDF o imágenes con información presupuestaria.<br>- Implementar OCR para extraer datos.<br>- Registrar presupuesto gastado automáticamente.</td>
<td>1. Integrar librería OCR.<br>2. Extraer datos de documentos.<br>3. Guardar en BD.</td>
<td>7 puntos</td>
</tr>
<tr>
<td>HU-021: Generación de alertas según presupuesto gastado</td>
<td>Lina Ballesteros (linasofi13)</td>
<td>- Alertar cuando una EVC haya gastado más del 80% del presupuesto.<br>- Enviar notificaciones automáticas a administradores.<br>- Mostrar indicadores en dashboard.</td>
<td>1. Implementar lógica de alertas.<br>2. Configurar notificaciones.<br>3. Diseñar UI de alertas.</td>
<td>5 puntos</td>
</tr>
<tr>
<td>HU-022: Dashboard ampliado con métricas del sistema</td>
<td>Juan Esteban García (Juanstevan1)</td>
<td>- Mostrar métricas de proveedores, EVCs y presupuesto.<br>- Filtros por tiempo y entidad.<br>- Representación visual con gráficas.</td>
<td>1. Definir métricas clave.<br>2. Implementar visualización.<br>3. Agregar opciones de filtrado.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HU-023: Gestión de roles y autenticación de usuarios</td>
<td>Juan Diego Llorente (jdllorento)</td>
<td>- Crear roles: Administrador, Auditor, Usuario Regular.<br>- Control de acceso según permisos.<br>- Implementar autenticación JWT.</td>
<td>1. Diseñar estructura de roles.<br>2. Implementar autenticación basada en JWT.<br>3. Configurar permisos de acceso.</td>
<td>6 puntos</td>
</tr>
<tr>
<td>HU-024: Desarrollo inicial del módulo de asignación presupuestal</td>
<td>David Grisales (dgrisalesp)</td>
<td>- Implementar gestión de bolsas presupuestales.<br>- Permitir asignación de presupuesto a EVCs.<br>- Registro de transacciones presupuestales.</td>
<td>1. Diseñar base de datos de presupuesto.<br>2. Implementar lógica de asignación.<br>3. Crear interfaz de gestión.</td>
<td>7 puntos</td>
</tr>
</tbody>
</table>

<hr>
</body>
</html>


---

## 🎭 **1.3 Evidencias de las Ceremonias**  
1. Reunión #1 - Planeación Sprint 1 

Grabación de la reunión: [Link](https://teams.microsoft.com/l/meetingrecap?driveId=b%21i9t_IBQyGkKkK7N4Bl2iFo5Y-501cqBOg0YpVM9EFqhJU4BAuMi1SKj9ubUKsbxH&driveItemId=012KSXOWEEEML5MPIJIZBLKCFFQII4VFAD&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Flsballestm_eafit_edu_co%2FEYQjF9Y9CUZCtQilghHKlAMBNfx-PBU7QOeVE6FCUTF17A&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2Fpersonal%2Flsballestm_eafit_edu_co%2FDocuments%2FGrabaciones%2FReuni%25C3%25B3n%2520Proyecto%2520EAFIT-20250203_144518-Meeting%2520Recording.mp4%3Fweb%3D1&iCalUid=040000008200e00074c5b7101a82e008000000002ff0c48f7276db0100000000000000001000000060745b6909d5204db29be80c04dc2e91&threadId=19%3Ameeting_MzlhYzM4ODktZTFhOS00NTYzLTlhNjItYWE3MGY1NGIwYWZj%40thread.v2&organizerId=df668562-17e6-4717-841b-68f95b806f36&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=cd9909de-0495-4922-ae68-09522bb20276&threadType=Meeting&meetingType=Scheduled&subType=RecapSharingLink_RecapCore)

---

## 🏆 **1.4 Primera versión del Plan de Negocios**  
### 📌 **Resumen Ejecutivo**  
- Descripción del Negocio  
- Fundadores/Equipo de Gestión  
- Productos/Servicios  
- Mercado Objetivo  
- Competencia  
- Objetivos a Corto y Largo Plazo  

### 📌 **Descripción del Negocio**  
- Historia y Antecedentes  
- Misión y Visión  
- Valores  

### 📌 **Análisis del Mercado**  
- Investigación de Mercado  
- Segmentación del Mercado  
- Clientes Objetivo  
- Análisis de Competencia  

### 📌 **Producto o Servicio**  
- Descripción del Producto/Servicio  
- Propuesta de Valor  
- Ciclo de Vida del Producto  

### 📌 **Implementación**  
- Cronograma  
- Hitos Clave  
- Recursos Necesarios  

### 📌 **Riesgos y Contingencias**  
- Análisis de Riesgos  
- Estrategias de Contingencia  

---

## 🔍 **1.5 Pruebas de Usabilidad**  
Se debe documentar la prueba de usabilidad sobre la interfaz de usuario y el prototipo funcional o semifuncional.

- **Prototipo Funcional / Semifuncional**  
  - Enlace al prototipo  
  - Descripción de las funcionalidades clave  
  - Evidencias de pruebas realizadas  

- **Resultados de pruebas de usabilidad**  
  - Errores encontrados  
  - Sugerencias de mejora  
  - Evidencias (capturas, comentarios, etc.)  

---

## 🛠 **1.6 Diseño de Casos de Prueba Funcionales**  
Para cada historia de usuario se deben diseñar y ejecutar casos de prueba.  

- **Casos de prueba por historia de usuario**  
  - Descripción de la historia de usuario  
  - Criterios de aceptación  
  - Casos de prueba (positivos y negativos)  
  - Datos de prueba utilizados  
  - Ambiente de prueba  

- **Evidencia de ejecución**  
  - Resultados obtenidos  
  - Errores encontrados y registrados en backlog  

---

## ✅ **1.7 Checklist de Calidad del Software**  
El equipo debe verificar y documentar el cumplimiento de estándares de calidad en el código y pruebas unitarias.

- **Checklist de pruebas unitarias**  
  - Manejo de excepciones y mensajes de error  
  - Comentarios adecuados en el código  
  - Indentación y formato del código  
  - Nombres consistentes de variables y funciones  
  - Organización de archivos y carpetas  
  - Relación entre historias de usuario y código  

- **Análisis estático de código**  
  - Herramienta utilizada  
  - Configuración aplicada  
  - Resultados obtenidos  

- **Estándares de nombramiento**  
  - Justificación del estándar elegido  
  - Enlace a documentación o referencias  

- **Extras (opcional)**  
  - Pipeline de integración continua  
  - Estrategia de branching utilizada en Git  

---

