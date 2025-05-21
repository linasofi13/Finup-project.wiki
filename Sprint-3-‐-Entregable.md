

# 📦 **Proyecto Integrador 2 – Sprint 3: Producto Final**

---

## 🧹 1. Backlog al Día

* Enlace al backlog: [[🔗 Backlog](https://github.com/users/linasofi13/projects/2)]

# ✅ HU Completadas en Sprint 3

## 🧩 Épica: Asignación y Administración de Presupuesto
**Descripción general:** Gestionar la distribución presupuestaria y hacer seguimiento del gasto.

**Total HU completadas:** 8/8

---

### 🔹 HU-004: Distribución del presupuesto (#37) — *Encargado: Juan Diego Llorente*
**Descripción:**  
Como usuario, necesito distribuir el presupuesto disponible asignándolo a diferentes EVCs, para garantizar una adecuada gestión de los recursos financieros.

**Criterios de Aceptación:**
- El sistema debe permitir asignar un monto específico del presupuesto a cada EVC y Q.
- Se debe poder visualizar el monto total asignado y el saldo restante en el presupuesto.
- Se deben registrar comentarios sobre la asignación para justificar los cambios.
- Si un EVC ha solicitado un monto superior al promedio histórico, el sistema debe alertar al usuario.

---

### 🔹 HU-003: Visualización de reportes de asignación vs. gasto (#41) — *Encargado: Juan Esteban García*
**Descripción:**  
Como usuario, requiero visualizar un reporte de cuánto presupuesto se ha asignado y cuánto se ha gastado, para asegurar una correcta administración de los recursos.

**Criterios de Aceptación:**
- El sistema debe mostrar un dashboard con la asignación presupuestaria y el gasto real.
- Se deben utilizar colores (rojo, amarillo, verde) para indicar niveles de gasto según el presupuesto asignado.
- Se debe poder filtrar la información por EVC y periodo (Q, año).
- Debe haber una alerta automática si un EVC ha gastado más del 70% de su presupuesto antes de la mitad del Q.

---

### 🔹 HU-012: Alertas del uso del presupuesto de cada EVC (#42) — *Encargado: David Grisales*
**Descripción:**  
Como usuario deseo recibir alertas del uso del presupuesto de cada EVC para estar informado y poder tomar medidas correctivas de ser necesario.

**Criterios de Aceptación:**
- El sistema debe enviar alertas cuando el gasto de una EVC se esté acercando al máximo asignado.
- La visualización de las alertas debe ser intuitiva mediante notificaciones o recursos visuales.

---

### 🔹 HU-014: Análisis de eficiencia de las EVC para toma de decisiones (#43) — *Encargado: Lina Ballesteros*
**Descripción:**  
Como usuario requiero que la plataforma me permita ver análisis sobre la eficiencia de las EVC para tomar decisiones respecto a la asignación de presupuesto.

**Criterios de Aceptación:**
- Implementar herramientas de análisis basados en indicadores de eficiencia que Bancolombia ya posee.
- Usar los valores del análisis y generar información visual (gráficas, indicadores) para facilitar la toma de decisiones.

---

### 🔹 HUNF-003: Disponibilidad (#44) — *Encargado: Lina Ballesteros*
**Descripción:**  
Como usuario, requiero que la plataforma sea confiable y esté disponible la mayoría del tiempo.

**Criterios de Aceptación:**
- Se deben hacer copias de seguridad automáticamente en la base de datos.
- En caso de no disponibilidad del aplicativo, se debe recuperar de manera rápida sin paralizar las actividades.

---

### 🔹 HU-016: Gestión de talentos y su asignación a EVC (#129) — *Encargado: David Grisales*
**Descripción:**  
Como usuario, quiero gestionar y asignar talentos según país y costo, para poder construir equipos eficientes y adaptados a las necesidades del proyecto.

**Criterios de Aceptación:**
- Al asignar talentos a una EVC, se puede filtrar interactivamente por:
  - País
  - Rango de precio en USD
- Se debe poder visualizar el listado de talentos asignados a la EVC.

---

### 🔹 HU-017: Gestión de gastos manuales en EVC (#130) — *Encargado: Juan Esteban García*
**Descripción:**  
Como usuario, quiero registrar gastos manuales asociados a cuatrimestres, para tener trazabilidad de egresos no ligados directamente a talentos u otros módulos.

**Criterios de Aceptación:**
- Desde la vista de detalle de una EVC, se puede abrir un formulario para crear un gasto manual.
- El gasto ingresado se refleja en la EVC.

---

### 🔹 HU-018: Mejora de la interfaz de usuario en vistas de EVC y quarters (#131) — *Encargado: Lina Ballesteros*
**Descripción:**  
Como usuario del sistema, quiero visualizar la información de EVCs y quarters de forma más clara, moderna y organizada, para comprender rápidamente los estados, asignaciones y gastos, y facilitar la toma de decisiones.

**Criterios de Aceptación:**
- La vista detallada de una EVC debe mostrar claramente los datos básicos (líderes, entorno, estado).
- La sección de quarters asignados debe organizar la información con tarjetas o bloques visuales separados por trimestre.
- Deben mostrarse barras o indicadores visuales del porcentaje de presupuesto asignado y gastado por quarter.
- El diseño debe seguir el mockup propuesto.


* HU no alcanzadas y razones de postergación o eliminación.

---

## 🎬 2. Evidencias de Ceremonias

* Reunión de planeación Sprint 3: [[🎥 Link](https://teams.microsoft.com/l/meetingrecap?driveId=b%21i9t_IBQyGkKkK7N4Bl2iFo5Y-501cqBOg0YpVM9EFqhJU4BAuMi1SKj9ubUKsbxH&driveItemId=012KSXOWGY6VJ3NZSGIJAYK2AZSMNICOGQ&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Flsballestm_eafit_edu_co%2FEdj1U7bmRkJBhWgZkxqBONAB-su5np4-jP73jXXU8PslBg&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Flsballestm_eafit_edu_co%2FEdj1U7bmRkJBhWgZkxqBONAB-su5np4-jP73jXXU8PslBg&iCalUid=040000008200E00074C5B7101A82E00807E90506F14B389D9F7ADB01000000000000000010000000917D2839F122CF46B51FB2A13869753B&masterICalUid=040000008200e00074c5b7101a82e00800000000f14b389d9f7adb01000000000000000010000000917d2839f122cf46b51fb2a13869753b&threadId=19%3Ameeting_YTVmODUyYTEtMjNiNi00YTM4LWFkMmUtZjMzZWJhMDE1YzBm%40thread.v2&organizerId=df668562-17e6-4717-841b-68f95b806f36&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=4d4d102d-fe31-47a0-98fd-6d4b3f2aeed9&threadType=Meeting&meetingType=Recurring&subType=RecapSharingLink_RecapChiclet)]

---

## 📝 Resumen – Reunión Sprint Final

### ✅ **Decisiones clave**

* Cambiar el término **"proveedores" por "talentos"** (solo en frontend).
* Agregar **fecha inicio y fin** a contrataciones (evaluar si usar atributos o tabla nueva).
* **Refactorizar el frontend**: separar lógica, eliminar variables quemadas y preparar para despliegue.
* Priorizar el **despliegue** para realizar pruebas reales (Andrés presencial, Mayra virtual).

---

### 🛠️ Funcionalidades por implementar o revisar

* **Alertas**: revisar funcionamiento actual y agregar nuevas.
* **Dashboard**: incluir total asignado, gastado y filtros por año/período.
* **Gastos manuales**: permitir registrar sin factura.
* **Asignación de talentos**: implementar filtros por país y rango de precio.

---

### 💼 Módulo de bolsas presupuestales

* Crear tabla y CRUD.
* Relacionarlas con EVCs.
* Definir si son **parciales** con un campo booleano.

---

### 👥 Tareas asignadas

* **Lina**: alertas, despliegue, refactorización.
* **David**: recomendaciones en EVC, fechas de contratación.
* **Juan Diego**: rediseño vista EVC, dashboard, filtros.
* **Manu**: CRUD de bolsas, apoyo si hay tiempo.

---

### 🕓 Tareas opcionales (si hay tiempo)

* Entregas de valor por EVC.
* Células dentro de las EVC.
* Métricas analíticas por rol.

---


* Reunión de Pruebas de Usabilidad: [[🎥 Link](https://teams.microsoft.com/l/meetingrecap?driveId=b%21i9t_IBQyGkKkK7N4Bl2iFo5Y-501cqBOg0YpVM9EFqhJU4BAuMi1SKj9ubUKsbxH&driveItemId=012KSXOWE6T3P3S6R4FFC324DVCPL63ITJ&sitePath=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Flsballestm_eafit_edu_co%2FEZ6e37l6PClFvXB1E9ftomkBqNea9mi_0UHK5AyNCqYP1A&fileUrl=https%3A%2F%2Feafit-my.sharepoint.com%2F%3Av%3A%2Fg%2Fpersonal%2Flsballestm_eafit_edu_co%2FEZ6e37l6PClFvXB1E9ftomkBqNea9mi_0UHK5AyNCqYP1A&iCalUid=040000008200e00074c5b7101a82e00800000000e3e303dfb4c6db01000000000000000010000000bd75c4e1249381499518c7dd051ead1d&threadId=19%3Ameeting_YWY0NzkwNTYtMzZjZS00Y2ZlLWJhMzAtMzUyMDkxYzNhMWU4%40thread.v2&organizerId=df668562-17e6-4717-841b-68f95b806f36&tenantId=99f7b55e-9cbe-467b-8143-919782918afb&callId=2bb084f6-c296-4e2c-b143-538720b01b4e&threadType=Meeting&meetingType=Scheduled&subType=RecapSharingLink_RecapChiclet)]

---

## 🧪 Resumen – Reunión de Pruebas de Usabilidad 

### 🎯 **Objetivo**

Realizar pruebas de usabilidad con usuarios reales para validar el funcionamiento del sistema antes de la entrega final del proyecto.

---

### 👤 **Participantes clave**

* **Equipo**: Lina Ballesteros, David Grisales, Juan Diego Llorente, Juan Esteban García.
* **Usuarios**: Mayra Zamora (cliente objetivo) y Leidy Copete (participante de prueba).

---

### 💻 **Actividades realizadas**

* Breve introducción del proyecto y módulos disponibles:

  * Gestión de talentos
  * EVCS
  * Asignación presupuestal
  * Analítica
  * Gestión documental
  * Configuración de alertas
* Se compartió el link de acceso a la plataforma.
* Se crearon cuentas para las usuarias.
* Se organizaron **dos salas** para hacer las pruebas de forma **individual y acompañada** por miembros del equipo.

---

## 🧪 3. Casos de Prueba

* Listado de casos de prueba ejecutados por historia de usuario: Encontrado en el tablero del testing, aquí cada caso de prueba está asociado a una historia de usuario padre del tablero del backlog.

* Resultados: 
    - Exitoso: Estos casos fueron pasados por el sistema con éxito, cumpliendo con los criterios de aceptación
    - Fallido: Estos casos no fueron pasados por el sistema
    - Ejecución parcial: Casos de prueba que están construidos pero aún no se pueden tener en cuenta como medida de desempeño del sistema
    - En construcción: Estos casos se han dejado de lado con prioridad baja debido a que corresponden a historias de usuario con las que se decidió no continuar el desarrollo

* Evidencias (ejecución local)

![image](https://github.com/user-attachments/assets/d01ba522-a2c9-4ace-8695-03f8aa11abe3)

* Enlace a tablero de pruebas: [FinUp-Testing](https://github.com/users/linasofi13/projects/3/views/1)

---

## 🤖 4. Pruebas Automáticas

* Herramientas: Jest, Pytest, GitHub Actions.
* Tipos de pruebas:
    - Integración:
        - Estamos probando la interacción entre múltiples componentes (backend, DB)
        - Verifican la integración con servicios externos (APIs)
        - Validan el flujo completo de datos desde la UI hasta el backend
    - Funcionales:
        - Validan el comportamiento desde la perspectiva del usuario
        - Verifican que la aplicación funcione como se espera en situaciones reales
* Evidencia del último workflow

![image](https://github.com/user-attachments/assets/5434f6b5-4dfd-4c83-a445-6c3bbf7c681e)
![image](https://github.com/user-attachments/assets/238b15a4-eb19-43c5-8f75-a5eaa3a9e56e)

* Indicador de cobertura y reporte.

![image](https://github.com/user-attachments/assets/36a05773-08fa-4246-9df3-9b424a10a93d)

Generado con cada ejecución del workflow

![image](https://github.com/user-attachments/assets/412c2a5d-4d73-441f-a237-038921d427ba)

Reporte de cobertura ejemplo

---

## 👨‍💻 5. Resultados de Pruebas de Usabilidad

* Protocolo aplicado: Especificado en la página de la Wiki: [Protocolo Pruebas de Usabilidad](https://github.com/linasofi13/Finup-project/wiki/Protocolo-de-pruebas-de-usabilidad)

* Perfil de los usuarios evaluadores:
    - Mayra: Principal usuario final del aplicativo, encargada de gestión general de las EVCs, talentos, proveedores y bolsas presupuestales.
    - Leydi: Líder funcional de EVC, encargada de solicitud de presupuestos, supervisión de equipos de trabajo, etc.

* Resultados principales:
    - A rasgos generales, amplia satisfacción con la usabilidad del sistema, facilidad en la navegación.
    - Feedback con respecto a posibles mejoras estructurales en el cómo se organizan y relacionan ciertos elementos en la empresa.
    - Feedback con respecto a mejoras sutiles en la interfaz para mejorar la experiencia aún más.

* Reporte completo con resultados y conclusiones de tareas específicas en: [Reporte Pruebas Usabilidad](https://github.com/linasofi13/Finup-project/wiki/Reporte-‐-Pruebas-de-Usabilidad)

---

## 📘 6. Manual de Usuario

* Enlace al manual: [[📄 Manual PDF o Notion](https://chatgpt.com/g/g-p-67aa3ec2a7b081919983ea0cad3195bb-proyecto-integrador2/c/...)](...)
* Contenido mínimo:

  * Acceso/login
  * Gestión de proveedores
  * Gestión de EVC
  * Carga presupuestal
  * Lectura de OCR
  * Visualización de dashboards y alertas

---

7. 🚀 Despliegue del Sistema
- URL del sistema (frontend): [🌐 http://finup.sytes.net:3000](http://finup.sytes.net:3000/)

- Documentación de la API (backend): [📘 http://18.215.1.226:8000/docs](http://18.215.1.226:8000/docs)

- Plataforma de hosting: AWS EC2 (instancia t2.large)

- Tecnología de despliegue: Docker

- Configuración de red:

- Security Group con puertos 3000 (frontend) y 8000 (API) expuestos

Evidencia:
![image](https://github.com/user-attachments/assets/a867620a-8187-4a40-8bd2-442550bb11c4)
![image](https://github.com/user-attachments/assets/4c1e475f-b0e1-4e78-b30d-bcc67338c366)
![image](https://github.com/user-attachments/assets/98948590-8dc4-4c19-a14d-d2890c0031c3)
![image](https://github.com/user-attachments/assets/a3a126bc-7193-44b5-8796-d392d92e11b1)



---

## 💼 8. Plan de Negocios Final

### 8.1 ⚠️ Riesgos y Contingencias

### 🔍 8.1.1 Análisis de Riesgos
| Riesgo                                                             | Probabilidad | Impacto | Descripción                                                                                             |
|-------------------------------------------------------------------|:------------:|:-------:|---------------------------------------------------------------------------------------------------------|
| ⚠️ Complejidad del módulo de asignación presupuestal (HU-024)     |    Alta      |   Alto  | La lógica de asignación por EVC y cuatrimestre implica validaciones y cálculos complejos que pueden retrasar la entrega. |
| ⚠️ Demoras en la generación de alertas presupuestales (HU-021)    |    Media     |   Alto  | La configuración y prueba de umbrales de gasto puede requerir iteraciones, afectando el cronograma.     |
| ⚠️ Errores en la incorporación de fechas de contratación (HU-015) |    Media     |  Medio  | Validar y almacenar correctamente fechas de inicio/fin puede causar conflictos de formato o de zona horaria. |
| ⚠️ Integración OCR en registro de gastos (HU-020)                |    Baja      |  Medio  | Fallos en la lectura automática de facturas pueden generar datos incorrectos o requerir intervención manual. |
| ⚠️ Rendimiento de dashboards y notificaciones                     |    Media     |  Medio  | Consultas simultáneas y renderizado de gráficos pueden ralentizar la UI, deteriorando la experiencia de usuario. |

### 🛡️ 8.1.2 Estrategias de Contingencia
- **Módulo de asignación presupuestal (HU-024)**  
  - Fragmentar la historia en subtareas (DB, lógica, UI) con entregas parciales y revisión de pares.  
  - Escribir pruebas unitarias específicas para todos los cálculos y escenarios límite antes de la integración final.

- **Generación de alertas (HU-021)**  
  - Crear mocks de escenarios de gasto y validar umbrales en un entorno de staging.  
  - Registrar en logs toda notificación fallida y presentar un dashboard de métricas de alertas.

- **Fechas de contratación (HU-015)**  
  - Adoptar formato ISO 8601 y validaciones front/back estrictas.  
  - Probar casos extremos: contratos sin fecha de fin, fechas futuras y migración de datos históricos.

- **OCR para registro de gastos (HU-020)**  
  - Implementar flujo de respaldo manual para extracción de valores cuando falle el OCR.  
  - Ejecutar pruebas de precisión con un conjunto variado de facturas reales.

- **Rendimiento de dashboards**  
  - Aplicar paginación y caching para consultas pesadas.  
  - Monitorizar latencias (> 500 ms) y optimizar índices en la base de datos según métricas de APM.

### 🚧 8.1.3 Acciones implementadas o planificadas frente a riesgos altos
- **Complejidad del módulo de asignación presupuestal (HU-024)**  
  - ✅ *Implementado:* Desglose en subtareas DB, lógica y UI con entregas semanales.  
  - ✅ *Planificado:* Suite de tests unitarios automatizados y revisiones de código colaborativas cada sprint.

- **Demoras en la generación de alertas presupuestales (HU-021)**  
  - ✅ *Implementado:* Entorno de staging con datos simulados para validar umbrales críticos.  
  - ✅ *Planificado:* Pipeline de CI que ejecuta diariamente pruebas de estrés de alertas y reportes automáticos de fallos.

---


### 8.2 Conclusión – Viabilidad del Proyecto

El producto desarrollado para la gestión financiera de los Equipos de Valor Continuo (EVC) en Bancolombia demostró ser técnicamente y financieramente viable a través de la implementación exitosa de un MVP que automatiza procesos críticos, reduce riesgos operativos asociados a la carga manual de datos y mejora la precisión en la asignación de presupuestos, análisis de proveedores y control de gastos. Este sistema aporta un valor significativo al cliente al optimizar la eficiencia operativa y facilitar la toma de decisiones basada en datos confiables. Además, presenta un alto potencial de crecimiento mediante la incorporación de nuevas funcionalidades como la gestión de entregas de valor, que permitiría evaluar el desempeño de los equipos de forma más integral. En un contexto real, el producto muestra un sólido potencial de sostenibilidad al resolver necesidades clave del negocio, ser escalable y adaptable a futuras integraciones, lo cual favorece su adopción y permanencia en el tiempo.


---

