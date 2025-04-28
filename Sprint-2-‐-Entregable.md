---

# 📚 Proyecto Integrador 2 - Sprint 2  
**Wiki de Documentación**

---

## 🧩 1. Producto Software

- **Descripción del Producto:**
  - Plataforma web para la gestión de capacidad y presupuestos de Equipos de Valor Continuo en Bancolombia Panamá.
  - Módulos: Gestión de Proveedores, EVCs, Asignación Presupuestal, Documental y Analítica.
  
- **Avance de Funcionalidad Comprometida:**
  - [ ] Proveedores
  - [ ] EVCs
  - [ ] Asignación presupuestal
  - [ ] Gestión documental
  - [ ] Dashboards y notificaciones

---

## 📜 2. Actualización de Documentos de Entregas Pasadas

- **Notas de cambios:**
  - [ ] Actualización de modelo de datos
  - [ ] Mejoras en plan de negocios
  - [ ] Mejoras en backlog y estructura de arquitectura

---

## 🧹 3. Backlog

- **Sprint 2:** 

  - **HU completadas:**
    - HU-022: Dashboard ampliado con métricas del sistema (#68)
    - HU-010: Organización jerárquica de los grupos de personal (#48)
    - HU-016: Permitir que el administrador cambie el estado de una EVC de "Activa" a "Inactiva" (#50)
    - HU-017: Implementación de un sistema de notificaciones (#64)
    - HU-020: Lectura de documentos con OCR para registro de presupuesto (#66)
    - HU-023: Gestión de roles y autenticación de usuarios (#69)
    - HU-040: Reestructuración de la base de datos en PostgreSQL (#106)
    - HU-035: Gestionar los documentos en la nube (#105)

  - **HU pendientes para seguir trabajando en Sprint 3:**
    - HU-024: Desarrollo inicial del módulo de asignación presupuestal (#70)
    - HU-021: Generación de alertas (#67)
    - HU-015: Agregar fechas de inicio y fin a la contratación de roles de proveedores (#49)

---

## 🎥 4. Evidencias de Ceremonias

- **Reunión #1 - Planeación Sprint 2:** [Link a grabación](https://eafit-my.sharepoint.com/:v:/g/personal/lsballestm_eafit_edu_co/Ef9w__c-bTlPgsxLC1k1S6wBcF7zGbI78FIUox0-NfQ5Cg?e=Jje7N2&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

![image](https://github.com/user-attachments/assets/d33d37cf-1cba-4f37-946e-15388f7ebaf7)

La reunión se centró en organizar las actividades pendientes y planificar el trabajo de los siguientes sprints. Se revisaron los avances respecto a las tareas de Sprint 2, especialmente la integración de la base de datos y la estructura del frontend. Se acordó corregir malas prácticas detectadas en el código, dividir mejor la lógica de frontend, y normalizar el acceso a la base de datos mediante archivos de entorno. También se discutió sobre la necesidad de tener una versión funcional desplegada para pruebas, aunque inicialmente sea en un hosting sencillo como Vercel. Se asignaron tareas específicas para organizar la gestión de EVCs, generación de alertas presupuestales, creación de roles de usuario y ampliación del dashboard de métricas. Se destacó la importancia de trabajar de forma ordenada para no repetir los problemas de retrasos del sprint anterior.

* ¿Cómo integrar correctamente la base de datos de David con la estructura de Juan?
* ¿Quién se encargará de arreglar la conexión centralizada a la base de datos usando variables de entorno (.env)?
* ¿Cómo se organizarán los roles y las autenticaciones de usuarios en el sistema?
* ¿Se debe implementar notificaciones por correo electrónico o es suficiente con alertas internas en la plataforma?
* ¿Qué tareas específicas asumirá cada integrante para este nuevo sprint?
* ¿Cómo mejorar la estructura del frontend para separar lógicas y optimizar la calidad del código?
* ¿Cómo organizar la creación, actualización y eliminación de EVCs asegurando las reglas de negocio?
* ¿Es necesario desplegar una versión de prueba del sistema antes de finalizar el Sprint 2?
* ¿Qué prioridad tienen las tareas relacionadas con la generación de alertas de gasto presupuestal?
* ¿Cuándo y cómo se realizarán los reportes de avance semanales dentro del equipo?

- **Reunión #2 - Seguimiento Sprint 2 con Andrés:** [Link a grabación](https://eafit-my.sharepoint.com/:v:/g/personal/lsballestm_eafit_edu_co/ERpWoW3EkKtAkFWRM-GzYMQBlu2QvDWs3e9lGJlY9xLhxw?e=MZTHvE&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

![image](https://github.com/user-attachments/assets/5afc7023-fea5-4952-8177-9edd597464e0)

La reunión se enfocó en revisar y ajustar el Acuerdo de Voluntades entre el equipo de estudiantes y Bancolombia Panamá. Se discutieron los temas legales relacionados con la entrega del proyecto, aclarando que el área jurídica de Bancolombia requiere que todo quede explícito para evitar riesgos jurídicos futuros. Se acordó que los estudiantes podrán certificar su participación en el proyecto para fortalecer sus hojas de vida, y que Bancolombia reconocerá esta experiencia. Además, se dejó claro que la propiedad intelectual (código y solución) será entregada completamente al banco, respetando los derechos de autor en favor de Bancolombia. 

* ¿Cómo debe quedar registrado el compromiso de Bancolombia respecto a la certificación de la experiencia de los estudiantes?
* ¿Qué nivel de propiedad intelectual sobre el código y la solución se entregará a Bancolombia?
* ¿Cómo debe registrarse formalmente la entrega de los recursos y productos del proyecto?
* ¿Qué condiciones deben quedar claras sobre la provisión de recursos y apoyo de la empresa?
* ¿Puede realizarse la entrega final de manera presencial en las oficinas del banco? ¿Qué logística se debe organizar?
* ¿Qué protocolos se deben seguir para garantizar la confidencialidad de la información manejada durante el proyecto?
* ¿Qué sucede en caso de conflictos o desacuerdos durante el proyecto y cómo se resolverían?

- **Reunión #3 - Reunión Avances y Pendientes :** [Link a grabación](https://eafit-my.sharepoint.com/:v:/g/personal/lsballestm_eafit_edu_co/EaEW_XQGTGNEh_4jgCNecJoBmuwzmiBxDbSJzgr-ZK4iEg?e=WuYAjG&nav=eyJyZWZlcnJhbEluZm8iOnsicmVmZXJyYWxBcHAiOiJTdHJlYW1XZWJBcHAiLCJyZWZlcnJhbFZpZXciOiJTaGFyZURpYWxvZy1MaW5rIiwicmVmZXJyYWxBcHBQbGF0Zm9ybSI6IldlYiIsInJlZmVycmFsTW9kZSI6InZpZXcifX0%3D)

![image](https://github.com/user-attachments/assets/69c7537a-ee8a-4e50-9a5d-262dc46b861b)

La reunión tuvo como objetivo definir el mínimo necesario para la creación de EVCs (Equipos de Valor Continuo) en la plataforma. Se acordó que el único campo obligatorio será el nombre de la EVC, permitiendo que otros campos como líder técnico, entorno y proyecto sean opcionales para facilitar la creación rápida y posterior edición de los registros. Además, se discutió la estructura de las notificaciones internas del sistema: se buscará alertar sobre asignaciones inusuales de costos (por ejemplo, proveedores que superen en 30% el promedio) y sobre eventos importantes como la creación de roles incompletos o documentos pendientes. También se planteó la necesidad de mejorar la manera de registrar gastos a partir de facturas, implementando OCR para extraer el valor automáticamente y así poder calcular el porcentaje de gasto frente al presupuesto asignado. Finalmente, se hizo énfasis en mejorar la comunicación del equipo mediante resúmenes o videos cortos en lugar de largas cadenas de mensajes, y en la importancia de concentrar los esfuerzos en terminar notificaciones y la gestión de gastos antes de la fecha límite.

* ¿Qué campos deben ser obligatorios al momento de crear una nueva EVC?
* ¿Cómo permitir flexibilidad en la creación y posterior edición de la información de EVCs?
* ¿Qué tipo de notificaciones debe implementar el sistema para alertar eventos críticos?
* ¿Cómo detectar cuando un proveedor asignado supera el 30% del costo promedio y generar una alerta?
* ¿Cómo registrar gastos de manera sencilla extrayendo automáticamente valores de facturas?
* ¿Cómo mejorar la comunicación del equipo para evitar saturar los canales de mensajería?
* ¿Qué tareas son prioritarias para finalizar antes de la entrega (notificaciones y gestión de gastos)?
* ¿Cómo organizar el trabajo pendiente de documentación y plan de negocios una vez terminada la parte funcional?

---

## 🧪 5. Casos de Prueba Sprint 2

- **Casos de prueba diseñados y ejecutados:**
  - [ ] HU específicas del sprint
  - [ ] Resultados de ejecución
  - [ ] Evidencias de validación

---

## 💼 6. Segunda versión del Plan de Negocios

### 6.1 Estrategia de Marketing y Ventas

- **Objetivo:**
  - Definir estrategias para posicionar la solución en Bancolombia Panamá.
  
- **Estrategias:**
  - [ ] Email marketing interno
  - [ ] Presentaciones institucionales
  - [ ] Manual de usuario y capacitaciones
  - [ ] Branding adaptado a Bancolombia

---

## 📊 7. Finanzas

### 7.1 Presupuesto pre-operación
El presupuesto pre-operacional fue construido considerando el contexto real del proyecto para Bancolombia Panamá, contemplando dos tipos de aportes: los propios del equipo emprendedor, que incluyen la provisión de equipos periféricos, materiales de apoyo y transporte local; y los recursos que asumiría el cliente, como la contratación del equipo de desarrollo, infraestructura cloud, licencias de software, dominio, seguridad informática y registro de propiedad intelectual. Para su cálculo, se estimó un pago mensual de 500USD por persona durante cuatro meses, se consolidaron las licencias necesarias en un paquete económico de 250 USD, y se dimensionó la infraestructura y medidas de seguridad de acuerdo con los requerimientos básicos para un MVP bancario. Se realizaron ajustes responsables para mantener el presupuesto realista pero profesional, garantizando la viabilidad económica de la solución en un entorno académico-aplicado.

- **Tabla de Rubros:**  
<html>
<body>
<hr>
<h1>📋 Presupuesto Global - Ejecución del Proyecto</h1>

RUBROS | Propio (equipo emprendedor) | Otras fuentes (Cliente: Bancolombia Panamá) | TOTAL (USD)
-- | -- | -- | --
PERSONAL (500 USD por persona mensual durante 4 meses) | 0 USD | 8,000 USD | 8,000 USD
EQUIPOS: Monitores, teclados, mouse adicionales | 600 USD | 0 USD | 600 USD
SOFTWARE: Licencias básicas y Pro (Copilot, Figma Pro, Slack, Trello Business) | 0 USD | 250 USD | 250 USD
INFRAESTRUCTURA CLOUD: Hosting: servidores EC2/GCP (instancia pequeña) | 0 USD | 800 USD | 800 USD
INFRAESTRUCTURA CLOUD: Base de datos administrada (AWS RDS/GCP CloudSQL) | 0 USD | 500 USD | 500 USD
INFRAESTRUCTURA CLOUD: Bucket de almacenamiento (S3/GCP Storage) | 0 USD | 300 USD | 300 USD
DOMINIO Y SEGURIDAD: Dominio web + certificado SSL extendido | 0 USD | 150 USD | 150 USD
MATERIALES DE APOYO: Papelería e impresiones de manuales | 20 USD | 0 USD | 20 USD
TRANSPORTE: Reuniones presenciales | 40 USD | 0 USD | 40 USD
MATERIAL BIBLIOGRÁFICO: Documentación gratuita online | 0 USD | 0 USD | 0 USD
REGISTRO Y PUBLICACIONES: Registro de propiedad intelectual | 0 USD | 200 USD | 200 USD
SERVICIOS TÉCNICOS: Auditoría de seguridad (pentesting básico) | 0 USD | 300 USD | 300 USD
SERVICIOS TÉCNICOS: Configuración inicial cloud y backups | 0 USD | 180 USD | 180 USD
TOTAL | 660 USD | 10,680 USD | 11,340 USD

## 7.2 Presupuesto de la operación

<html>
<body>
<!--StartFragment--><html><head></head><body>
<html>
<body>
<!--StartFragment--><html><head></head><body>
<hr>
<ul>
<li>
<p><strong>Costos Fijos:</strong></p>
</li>
</ul>

Rubro | Valor mensual (USD)
-- | --
Hosting servidores (instancia EC2 o GCP pequeña) | 200 USD
Base de datos administrada (AWS RDS o GCP CloudSQL) | 80 USD
Bucket de almacenamiento de documentos (S3/GCP Storage) | 20 USD
Dominio web + renovación de certificado SSL | 10 USD
Mantenimiento mínimo de infraestructura (actualizaciones, parches de seguridad) | 50 USD
Monitoreo básico de servidores (CloudWatch, etc.) | 40 USD
TOTAL COSTOS FIJOS | 400 USD


<hr>
</body></html><!--EndFragment-->
</body>
</html>
<hr>
<ul>
<li>
<p><strong>Costos Variables:</strong></p>
</li>
</ul>

Rubro | Valor por cliente o unidad (USD)
-- | --
OCR y procesamiento de documentos adicionales (por cliente activo) | 10 USD
Soporte técnico adicional (por cliente que solicite ayuda personalizada) | 15 USD
Consumo adicional de almacenamiento (por cliente) | 5 USD


<hr>
</body></html><!--EndFragment-->
</body>
</html>

### 7.3 Proyección Primer Año

- **Tipo de producto o servicio**
- **Proyección de clientes y ventas**
- **Ingresos, egresos y utilidad**
- **Balance y punto de equilibrio**
- **Gráfica de evolución**

---

## 👨‍💻 8. Protocolo de Pruebas de Usabilidad

- **Definición de usuarios de prueba:**
- **Objetivo de la prueba:**
- **Herramientas de evaluación:**
- **Plan de ejecución:**
- **Criterios de aceptación:**

_(*Recuerda que en Sprint 2 solo se planea, no se ejecutan aún las pruebas*)_

---

## 🔍 9. Pruebas Automáticas de Software

- **Estrategia de automatización:**
  - Tipos de pruebas (unitarias, integración, E2E).
  - Herramientas (pytest, Playwright, etc.).
  - Justificación de pruebas automáticas.

- **Cobertura de funcionalidades:**
  - [ ] Proveedores
  - [ ] EVCs
  - [ ] Presupuestos
  - [ ] Documentos
  - [ ] Notificaciones

- **Plan de ejecución CI/CD:**
  - GitHub Actions configurado.
  - Pruebas automáticas en cada Pull Request.

---

## 🎤 10. Sustentación

- **Equipo completo:**
- **Fecha de sustentación:**
- **Sprint Goal:**
- **Avances mostrados:**
- **Deudas o temas pendientes:**

---

