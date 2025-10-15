# 🐍 Gestor de Gastos CLI (Python - Lógica Funcional)

Este proyecto es una aplicación de consola (CLI) diseñada para registrar, consultar y totalizar gastos personales. Es el proyecto principal de mi formación inicial en Python, con un enfoque riguroso en la **lógica de control** y la **integridad de los datos de entrada**.

---

## ✨ Características Principales

* **Lógica Defensiva:** Implementación de funciones de validación robustas para garantizar que las entradas de fecha y montos sean correctas y estén dentro de rangos lógicos (ej. Días entre 1-31, años entre 1900-2100).
* **Manejo de Excepciones:** Uso de `try/except` para manejar errores de usuario (ingreso de texto donde se espera un número) y evitar que el programa colapse.
* **Consultas Flexibles:** El usuario puede consultar gastos individuales por **Fecha** y obtener totales acumulados por **Categoría** o **Período Mensual**.
* **Estructuras de Datos:** Uso eficiente de **Listas** (`gastos = []`) para almacenar colecciones y **Diccionarios** para modelar la estructura de cada gasto individual (Fecha, Monto, Categoría).

## 🛠️ Tecnologías

* **Python 3**
* Lógica de Programación y Flujo de Control (`while`, `if/elif/else`, `for`).
* Manejo de colecciones (Listas y Diccionarios).

## 🚧 Roadmap (Próximos Pasos)

Este proyecto está en desarrollo activo y será refactorizado para mejorar su arquitectura y funcionalidad:

1.  **Persistencia de Datos:** Implementación de la funcionalidad para **guardar y cargar** automáticamente los datos en un archivo externo (ej. CSV), para que los registros no se pierdan al cerrar la aplicación.
2.  **Arquitectura POO (Programación Orientada a Objetos):** Refactorización completa para utilizar **Clases** (`Gasto`, `GestorDeGastos`), mejorando la modularidad y el mantenimiento del código.

---

**Antonela S.** | **https://www.linkedin.com/in/antonela-magal%C3%AD-s%C3%A1nchez-8a8280133/**
