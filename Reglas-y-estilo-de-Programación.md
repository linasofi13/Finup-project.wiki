# 📖 Reglas y Estilo de Programación

## 📌 Introducción
Este documento define los estándares de estilo de codificación y las reglas de programación utilizadas en este proyecto basado en **FastAPI**. 

El objetivo de esta guía es asegurar un código **consistente, legible y mantenible** para facilitar la colaboración entre desarrolladores.

---

## 📝 1. Guía de Estilo de Programación

### 📍 Ubicación
Esta guía está alojada en el **Wiki de GitHub** y sigue estándares de estilo ampliamente utilizados como:
- **PEP 8**: [Guía oficial](https://peps.python.org/pep-0008/)
- **Google Python Style Guide**: [Ver guía](https://google.github.io/styleguide/pyguide.html)

---

### 📑 **Normas de Estilo Generales**
| 🏷️ **Regla** | 📜 **Descripción** |
|-------------|------------------|
| **Nombres de Variables y Métodos** | Usar nombres en inglés que sean descriptivos. <br> Seguir `snake_case` para variables y funciones. <br> Usar `PascalCase` para nombres de clases. |
| **Formato del Código** | Indentación de **4 espacios**. <br> Máximo **120 caracteres** por línea. <br> Espaciado consistente y líneas en blanco para legibilidad. |
| **Comentarios y Documentación** | Usar comentarios solo cuando sea necesario. <br> Documentar funciones y clases con **docstrings** siguiendo PEP 257. |
| **Estructura del Código** | Organizar **importaciones** en bloques: <br> 1️⃣ Librerías estándar <br> 2️⃣ Dependencias externas <br> 3️⃣ Módulos internos. |
| **Control de Versiones** | Seguir un formato claro para commits: <br> `feat: Agregado nuevo endpoint` <br> `fix: Corregido error en validación` <br> `refactor: Mejorada la consulta` |


---

## 🚀 2. Reglas de Programación

### 🛠️ **Buenas Prácticas vs Errores Comunes**
| ✅ **Buenas Prácticas** | ❌ **Errores a Evitar** |
|------------------|---------------------|
| Definir rutas en **routers** separados. | No escribir lógica dentro de los controladores. |
| Utilizar **Pydantic** para validaciones de datos. | No realizar validaciones manuales en los controladores. |
| Usar **Alembic** para manejar migraciones. | No modificar la base de datos directamente sin control de versiones. |
| Configurar variables de entorno con **dotenv**. | No hardcodear credenciales en el código. |

---

### 📂 **Estructura del Proyecto**
📌 **El proyecto debe seguir la siguiente estructura**:

```
fastapi_project/
│── app/
│   ├── main.py          # Punto de entrada de la aplicación
│   ├── routers/         # Carpeta para definir rutas separadas
│   │   ├── users.py
│   │   ├── products.py
│   ├── models/          # Modelos de la base de datos
│   │   ├── user.py
│   │   ├── product.py
│   ├── schemas/         # Validaciones con Pydantic
│   │   ├── user.py
│   │   ├── product.py
│   ├── templates/       # Plantillas HTML con Jinja2
│   │   ├── base.html
│   │   ├── home.html
│── requirements.txt     # Dependencias del proyecto
│── .env                 # Variables de entorno
│── README.md            # Documentación del proyecto
```

---

## 🔧 3. Automatización del Formateo de Código

Para asegurar que el código sigue las reglas de estilo, se recomienda el uso de herramientas de **formateo automático** y **linters**.

| 🛠️ **Herramienta** | ⚙️ **Comando** | 📌 **Descripción** |
|----------------|----------------|----------------|
| **Black** | `black .` | Formateador automático de código según PEP 8. |
| **Flake8** | `flake8 .` | Linter que detecta errores de estilo. |
| **isort** | `isort .` | Ordena las importaciones automáticamente. |

📌 **Ejecutar todos los comandos a la vez**:
```bash
black . && isort . && flake8 .
```

---

📌 **Notas Finales**
- Se recomienda realizar **revisiones de código periódicas** para asegurar el cumplimiento de estas normas.  
- Esta documentación debe mantenerse **actualizada** según evolucione el proyecto.  

📄 **Última actualización:** `{{ 10/02/2025 }}` 🚀
