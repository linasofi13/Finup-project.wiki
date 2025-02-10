
# **📄 Sprint 0 - Documentación del Proyecto**

## **1. Generalidades del Proyecto**
### 1.1 Descripción del Problema y su Solución Software 
 
Actualmente, los procesos de gestión de capacidad y análisis presupuestal en las EVC se realizan de manera manual generando una alta carga operativa, riesgos de errores humanos y falta de trazabilidad en la información. Esta gestión involucra la administración de proveedores, roles y costos, así como la asignación y monitoreo del presupuesto, lo cual resulta complejo al manejar grandes volúmenes de datos sin un sistema centralizado. Además, el proceso requiere consolidar información de diferentes fuentes, como áreas funcionales y financieras, lo que incrementa la dificultad de análisis y la toma de decisiones en tiempo real. 

Por lo anterior, la empresa busca una solución digital que automatice la carga y procesamiento de estos datos, permitiendo generar reportes analíticos, establecer comparaciones históricas y mejorar la eficiencia en la asignación y uso del presupuesto. Se propone desarrollar una plataforma web que permita la carga estructurada y análisis automatizado de archivos, generando reportes interactivos para mejorar la gestión presupuestaria de las EVC. La solución incluirá validación de datos, comparación entre asignación y uso real del presupuesto, alertas para inconsistencias, y dashboards/tableros de analítica visuales que faciliten la toma de decisiones, buscando una mayor precisión, trazabilidad y eficiencia en la administración del presupuesto.

### 1.2 Personas y Roles del Proyecto  
| **Persona**           | **Contacto**                                    | **Rol**                      |
|-----------------------|-----------------------------------------------|------------------------------|
| Lina Ballesteros      | lsballestm@eafit.edu.co / 3046568217          | Scrum Master / UX/UI        |
| David Grisales       | dgrisalesp@eafit.edu.co / 3243898922          | Arquitecto                  |
| Juan Diego Llorente  | jdllorento@eafit.edu.co / 3112874400          | Tester                      |
| Juan Esteban García  | jegarciag1@eafit.edu.co / 3015450781          | Desarrollador               |
| Andrés Felipe Álvarez | afalvarezb@eafit.edu.co / 316 4782855        | Product Owner               |


### 1.3 Público Objetivo y Contexto  
_(Listado del tipo de personas que usarán el sistema y su contexto de uso. Se recomienda un diagrama de contexto)_

### 1.4 Descripción del Proceso de Interacción  
_(Diagrama o texto explicando cómo cada tipo de usuario interactúa con el sistema)_

### 1.5 Glosario de Términos  

| **Término**                   | **Definición** |
|--------------------------------|---------------|
| **Equipo de Valor Continuo (EVC)** | Conjunto de personas organizadas en células de trabajo dentro de un entorno específico, responsables de la ejecución de estrategias y asignación de recursos. |
| **Gestión de Capacidad**       | Proceso que permite administrar la disponibilidad de recursos humanos y financieros para garantizar el cumplimiento de objetivos dentro de los EVCs. |
| **Proveedor de Talento**       | Empresa o entidad encargada de proveer servicios de personal tercerizado para los distintos roles dentro de los EVCs. |
| **Asignación Presupuestaria**  | Distribución del presupuesto disponible a diferentes EVCs y roles, asegurando un uso eficiente de los recursos financieros. |
| **Reporte Financiero**         | Informe generado por el sistema que permite visualizar la asignación, gasto y tendencias presupuestarias dentro de los EVCs. |
| **Células de Trabajo**         | Equipos dentro de los EVCs que ejecutan tareas específicas y están conformadas por profesionales con diferentes roles. |
| **Tablero de Control (Dashboard)** | Interfaz gráfica que proporciona una visualización centralizada de métricas clave, como costos, asignaciones y consumo de recursos. |
| **ERP Financiero**             | Sistema de planificación de recursos empresariales utilizado para integrar la información presupuestaria y validar asignaciones de gasto. |
| **Auditoría del Sistema**      | Proceso de revisión y registro de cambios dentro del sistema para garantizar la trazabilidad y seguridad de la información financiera y operativa. |
| **Indicadores de Gasto**       | Métricas utilizadas para evaluar el uso eficiente del presupuesto asignado, con categorizaciones de gasto (bajo, moderado y alto). |

## **Referencias**
Este glosario se actualizará continuamente con nuevos términos a medida que avance el desarrollo del sistema.

---

## **2. Determinación de Necesidades**
### 2.1 Técnicas de Elicitación de Requisitos
|         **Sesión**        | **Sesión # 1 Fecha: 3/2/2025** |
|---------------------------|--------------------------------|
| Descripción técnica usada | Entrevista: Nos reunimos con el Product Owner para hacerle preguntas y aclarar dudas respecto a el contexto del problema. |
|    Registro (Evidencia)   | Grabación y capturas de la reunión así como el material compartido con nosotros por el Product Owner. |
|  Conflictos presentados   | Incertidumbre al no tener órdenes específicas de lo que se quiere en la solución, la dinámica implicaba que nosotros ideáramos un mecanismo para mejorar el proceso manual actual. |
| Tema tratado en la sesión | Contextualización del proceso a automatizar, así como trasfondo del sistema de contratación y distribución de talento humano en la empresa, aproximaciones a la solución. |
|  Implicados en la sesión  | Miembros del equipo (Lina Ballesteros, David Grisales, Juan Diego Llorente, Juan Esteban García) y Andrés Felipe Álvarez. |

|         **Sesión**        | **Sesión # 2 Fecha: 8/2/2025** |
|---------------------------|--------------------------------|
| Descripción técnica usada | Reunión: Se reúne el equipo de trabajo para hacer una retrospectiva con toda la información que tenemos y empezar a planear detalles del proyecto. |
|    Registro (Evidencia)   | Grabación y capturas de la reunión. |
|  Conflictos presentados   | Interpretación de las tareas a presentar en el sprint 0 y planificación en varios aspectos para el desarrollo del proyecto. |
| Tema tratado en la sesión | Antecedentes de aplicativos similares, posibilidades de arquitectura, posibilidades de tecnologías, asignación de issues, establecimiento de identidad del equipo y proyecto, temas a consultar próximamente. |
|  Implicados en la sesión  | Miembros del equipo (Lina Ballesteros, David Grisales, Juan Diego Llorente) |

### 2.2 Exploración de Antecedentes y Aplicaciones Similares  
Aquí tienes tres aplicaciones con funcionalidades similares a las que se están planeando para el proyecto:  

---

## **1. Tickelia**  
**URL:** [https://www.tickelia.com/](https://www.tickelia.com)  

**Pantallas:**  

![image](https://github.com/user-attachments/assets/4ee277bf-1474-4ae1-87ac-ecb619542f10) 
![image](https://github.com/user-attachments/assets/56901766-5c73-4a66-a143-9967932405f7)

Tickelia es un sistema de gestión de gastos empresariales que permite cargar facturas y recibos, generar reportes financieros y analizar gastos por categorías. Su enfoque está en la digitalización de procesos contables con un sistema intuitivo basado en datos históricos.  

**Diferencia con nuestro proyecto:**  
- Tickelia se centra en la gestión de gastos individuales y reembolsos, mientras que nuestro proyecto se enfoca en asignación presupuestaria y análisis financiero global de los EVCs.  
- Tickelia automatiza procesos de aprobación y validación de facturas, mientras que nuestro sistema realizará comparaciones de proveedores y análisis de eficiencia presupuestaria.  

---

## **2. Prophix**

**URL:** [https://www.prophix.com/](https://www.prophix.com/)  

**Pantallas:**  

![image](https://github.com/user-attachments/assets/d930f685-cf2f-43e2-8c77-c4856d3174c6)
![image](https://github.com/user-attachments/assets/68e79bfc-305b-4e8a-bb8d-fec8056de8ee)

Prophix es una herramienta de gestión del rendimiento financiero que permite automatizar la planificación presupuestaria, hacer seguimiento de gastos y analizar costos en múltiples áreas de negocio.  

**Diferencia con nuestro proyecto:**  
- Prophix está diseñado para empresas con múltiples centros de costos, mientras que nuestro sistema será más específico en la gestión de capacidad de múltiples proveedores.  
- No incluye la funcionalidad de gestión de proveedores y comparación de costos entre ellos, algo clave en nuestro proyecto.  

---

## 5. Adaptive Planning (Workday)

**URL:** [https://www.workday.com/en-us/products/adaptive-planning/financial-planning/analytics-reporting.html)  

**Pantallas:**  

![image](https://github.com/user-attachments/assets/0fbbe012-b494-4bb1-a972-8d196abc309f)
![image](https://github.com/user-attachments/assets/9766f653-0388-4b27-8420-47ed176e9ef1)

Adaptive Insights es un software de*gestión financiera y planificación estratégica que permite analizar presupuestos, realizar modelado financiero y generar reportes de gastos e ingresos con gráficos detallados.  

**Diferencia con nuestro proyecto:**  
- Adaptive Insights se enfoca en planificación de negocios a un nivel general y corporativo, mientras que nuestro proyecto estará orientado a la gestión de capacidad y comparación de costos dentro de los unidades de trabajo.  
- No incluye una funcionalidad específica para alertas del uso de presupuesto, la cual es una funcionalidad que se espera desarrollar.  

---


## **3. User Story Mapping y Backlog del Producto**
### 3.1 Story Mapping  
_(Enlace a la plataforma donde se realizó el **Story Mapping** - Canva, Miro, etc.)_

### 3.2 Backlog del Producto  
_(Captura de pantalla del backlog en la plataforma de gestión de proyectos)_
- **Debe contener al menos 20 historias de usuario organizadas en épicas**
- **Las historias no funcionales deben estar diferenciadas (HU NF)**

---

## **4. Sprint Backlog**
_(Especificar las historias de usuario asignadas al Sprint 1 con detalles)_
- **Criterios de aceptación**
- **Responsable de cada historia**
- **Tareas necesarias para su implementación**
- **Estimación de esfuerzo**

---

## **5. Prototipos Iniciales**
_(Por cada actividad identificada en el diagrama de procesos, presentar una pantalla del sistema)_
- **Ejemplo:** Pantalla de registro de usuario, pantalla de carga de archivos, dashboard de reportes, etc.
- **Herramientas recomendadas:** Figma, Adobe XD, Balsamiq

---

# **📌 Base de Arquitectura**
## 1. Alcance  
_(Definir qué hará el sistema y su Producto Mínimo Viable - MVP)_

## 2. Descripción de los Componentes  
_(Listado de los módulos o componentes principales del sistema y sus funciones)_

## 3. Dimensión del Sistema  
_(Especificar la cantidad de usuarios, peticiones, tiempos de respuesta esperados, etc.)_

## 4. Requisitos No Funcionales *(Opcional)*  
_(Cualquier otro requisito que no esté en la sección de backlog)_

## 5. Diagrama de Clases  
_(Representación de los modelos de la aplicación - sin incluir controladores ni vistas)_

## 6. Diagrama de Componentes del Sistema  
_(Diagrama arquitectónico y justificación de la arquitectura elegida)_

---

# **📌 Repositorio del Proyecto**
## 1. Repositorio  
_(Enlace al repositorio público en GitHub, GitLab, Azure, etc.)_

## 2. Reglas y Estilo de Programación  
_(Guía de estilo y buenas prácticas del código - Puede estar en la Wiki o en un archivo README)_

---

# **📌 Evidencias de Ceremonias del Sprint**
_(Capturas de pantalla, informes y notas de reuniones realizadas en el equipo)_

---

