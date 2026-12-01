# 🎓 Sistema CRUD con SQLite y POO - C++ & Web

¡Bienvenido al sistema de administración de usuarios! Este proyecto implementa un **CRUD completo** con un frontend en **HTML, CSS y JavaScript**, y un backend en **C++** utilizando **Programación Orientada a Objetos (POO)** y una base de datos relacional **SQLite**.

Este repositorio corresponde a la **Actividad 34: Primeras clases del servidor**, donde se aplica el **Principio de Responsabilidad Única (SRP)** dividiendo el código en tres clases principales y migrando la persistencia de archivos de texto (`.txt`) a una base de datos SQL (`.db`).

---

## 🚀 Características Principales

* **Arquitectura POO:** Implementación del Principio de Responsabilidad Única (SRP) con clases dedicadas.
* **Base de Datos SQL:** Integración de SQLite para una persistencia de datos robusta, rápida y segura.
* **Consultas Preparadas:** Uso de `sqlite3_prepare_v2` y `sqlite3_bind_text` para prevenir inyecciones SQL.
* **Backend en C++:** Servidor HTTP ligero construido desde cero usando sockets POSIX.
* **Frontend Dinámico:** Interfaz interactiva adaptada para gestionar usuarios (Nombre, Usuario, Contraseña, Rol).

---

## 🏗️ Arquitectura del Servidor (SRP)

El servidor se ha dividido en tres clases con responsabilidades estrictamente separadas:

1. **`Usuario`**: Clase de datos pura. Solo contiene los atributos (`nombre`, `usuario`, `contrasena`, `rol`) y sus métodos de acceso (getters/setters). No sabe nada de HTTP ni de bases de datos.
2. **`BaseDatosSQL`**: Responsable exclusivo de la persistencia. Maneja la conexión a SQLite, la creación de tablas y las operaciones CRUD (`guardarUsuario`, `listarUsuarios`, etc.).
3. **`Servidor`**: Responsable de la capa de red y comunicación HTTP. Recibe las peticiones, parsea el JSON, interactúa con `BaseDatosSQL` y envía las respuestas al cliente.

---

## 🛠️ Tecnologías Utilizadas

| Entorno | Tecnologías |
| :--- | :--- |
| **Backend** | C++ (POO, Sockets, SQLite3) |
| **Frontend** | HTML5, CSS3, JavaScript (ES6+) |
| **Base de Datos**| SQLite (`sistema.db`) |

---

## 📂 Estructura del Proyecto

```text
Mi-Proyecto/
│
├── servidor.cpp       # Código fuente POO del servidor con SQLite
├── servidor           # Ejecutable compilado
├── data/
│   └── sistema.db     # Base de datos SQLite (se crea automáticamente)
│
├── index.html         # Interfaz gráfica del usuario
├── styless.css        # Estilos, diseño y fondo animado
├── app.js             # Lógica del cliente (Fetch API)
│
├── mi.png             # Logo del sistema
└── fondo.gif          # Imagen de fondo
