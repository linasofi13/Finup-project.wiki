

# 📦 **Proyecto Integrador 2 – Sprint 3: Producto Final**

---

## 🧹 1. Backlog al Día

* Enlace al proyecto: [[🔗 Link al tablero GitHub Projects](https://chatgpt.com/g/g-p-67aa3ec2a7b081919983ea0cad3195bb-proyecto-integrador2/c/...)](...)
* HU completadas en Sprint 3 con criterios de aceptación.
* HU no alcanzadas y razones de postergación o eliminación.

---

## 🎬 2. Evidencias de Ceremonias

* Reunión de planeación Sprint 3: [[🎥 Link o acta](https://chatgpt.com/g/g-p-67aa3ec2a7b081919983ea0cad3195bb-proyecto-integrador2/c/...)](...)
* Reunión de seguimiento: [[🎥 Link o acta](https://chatgpt.com/g/g-p-67aa3ec2a7b081919983ea0cad3195bb-proyecto-integrador2/c/...)](...)
* Reunión de cierre: [[🎥 Link o acta](https://chatgpt.com/g/g-p-67aa3ec2a7b081919983ea0cad3195bb-proyecto-integrador2/c/...)](...)
* Capturas de pantalla en caso de no haber grabación.

---

## 🧪 3. Casos de Prueba

* Listado de casos de prueba ejecutados por historia de usuario: Encontrado en el tablero del testing, aquí cada caso de prueba está asociado a una historia de usuario padre del tablero del backlog.

* Resultados: 
    - Exitoso: Estos casos fueron pasados por el sistema con éxito, cumpliendo con los criterios de aceptación
    - Fallido: Estos casos no fueron pasados por el sistema
    - Ejecución parcial: Casos de prueba que están construidos pero aún no se pueden tener en cuenta como medida de desempeño del sistema
    - En construcción: Estos casos se han dejado de lado con prioridad baja debido a que corresponden a historias de usuario con las que se decidió no continuar el desarrollo

* Evidencias (capturas de pantalla o logs).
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
* Evidencia del último workflow (captura/logs).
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

## ☁️ 7. Despliegue del Sistema

* URL del sistema desplegado: [[🌐 Enlace](https://chatgpt.com/g/g-p-67aa3ec2a7b081919983ea0cad3195bb-proyecto-integrador2/c/...)](...)
* Plataforma de hosting utilizada (ej. Vercel, AWS).
* Evidencia (captura o video de navegación real).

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

