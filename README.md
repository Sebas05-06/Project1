# 🏫 Sistema Académico - Gestión Integral

Sistema de gestión académica desarrollado en Python que permite administrar estudiantes y profesores desde una interfaz de consola interactiva.

---

## 📋 Descripción

El Sistema Académico es una aplicación de consola que centraliza la gestión de los actores principales de una institución educativa. Permite registrar, consultar, actualizar y eliminar información de estudiantes y profesores, además de mostrar estadísticas generales del sistema.

---

## ✨ Funcionalidades

- 🎓 **Gestión de Estudiantes** — Registro, consulta, edición y eliminación de estudiantes
- 👨‍🏫 **Gestión de Profesores** — Registro, consulta, edición y eliminación de profesores
- 📊 **Estadísticas Generales** — Resumen de totales, promedios y distribución por grados/especialidades
- ℹ️ **Información del Sistema** — Estado del almacenamiento y módulos disponibles
- 🔲 Gestión de Materias *(Próximamente)*
- 🔲 Gestión de Notas *(Próximamente)*

---

## 🛠️ Requisitos

- Python **3.14** o superior
- Sin dependencias externas (usa solo la librería estándar de Python)

> El proyecto fue desarrollado con Python 3.14.3 sobre Windows.

---

## 🚀 Instalación y uso

### 1. Clona el repositorio

```bash
git clone https://github.com/Sebas05-06/project1.git
cd project1
```

### 2. (Opcional) Crea un entorno virtual

```bash
python -m venv .venv
```

Actívalo:

- **Windows:**
  ```bash
  .venv\Scripts\activate
  ```
- **Linux / macOS:**
  ```bash
  source .venv/bin/activate
  ```

### 3. Ejecuta el sistema

```bash
python main.py
```

---

## 📁 Estructura del proyecto

```
SYSTEM_ACADEMIC/
├── main.py               # Punto de entrada principal
├── requirement.txt       # Dependencias del proyecto
├── README.md
└── src/
    ├── ui/
    │   ├── menu.py           # Menú de gestión de estudiantes
    │   └── teacher_menu.py   # Menú de gestión de profesores
    └── ...
```

---

## 💾 Almacenamiento

El sistema persiste los datos en archivos JSON locales:

| Archivo           | Contenido               |
|-------------------|-------------------------|
| `students.json`   | Datos de estudiantes    |
| `teachers.json`   | Datos de profesores     |

---

## 📌 Versión

**v2.0** — Estudiantes + Profesores

---

## 👤 Autor

**Sebas05-06** — [GitHub](https://github.com/Sebas05-06)
