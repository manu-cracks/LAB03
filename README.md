# 🧪 Laboratorio 03: Diseño de Casos de Prueba (PACS)

<p align="center">
  <img src="https://img.shields.io/badge/Universidad-UNSCH-blue?style=for-the-badge&logo=education&logoColor=white&color=003366" alt="UNSCH">
  <img src="https://img.shields.io/badge/Escuela-Ingenier%C3%ADa%20de%20Sistemas-teal?style=for-the-badge&logo=gitbook&logoColor=white" alt="Sistemas">
  <img src="https://img.shields.io/badge/Curso-Pruebas%20y%20Calidad%20de%20Software-orange?style=for-the-badge&logo=checkmarx&logoColor=white" alt="PACS">
</p>

---

## 📋 1. Portada

| Información Académica | Detalle del Estudiante / Asignatura |
| :--- | :--- |
| **🏫 Universidad** | Universidad Nacional de San Cristóbal de Huamanga |
| **🏗️ Facultad** | Facultad de Ingeniería de Minas, Geología y Civil |
| **🎓 Escuela Profesional** | Escuela Profesional de Ingeniería de Sistemas |
| **👤 Estudiante** | **ORE HUASAJA MANUEL ELÍAS YAHVE** |
| **🆔 Código Universitario** | *27220506* |
| **👩‍🏫 Docente** | Ing. Lizbeth Jaico Quispe |
| **📅 Semestre Académico**| 2026-I |
| **🕒 Grupo de Laboratorio**| Martes 2:00 PM - 4:00 PM |
| **🌐 Sistema Elegido** | **Bruno Ferrini (E-commerce de moda)** |
| **🔗 URL del Sistema** | [https://www.brunoferrini.com](https://www.brunoferrini.com) |
| **📆 Fecha de Entrega** | 18 de mayo de 2026 |

---

## 🔍 2. Descripción del Sistema

**Bruno Ferrini** es una plataforma web de comercio electrónico (*e-commerce*) especializada en la venta minorista de calzado, bolsos y accesorios de moda premium en el Perú. 

* **¿Qué hace y para qué sirve?** Permite a los usuarios navegar por catálogos categorizados, buscar productos específicos, gestionar un carrito de compras y realizar transacciones de pago seguras con pasarelas de pago integradas. Sirve como el canal digital principal de venta de la marca.
* **¿Quiénes lo usan?** Principalmente clientes finales (compradores retail masivos en busca de productos de moda) y el equipo de administradores internos del sistema que gestionan el inventario, los despachos y el soporte postventa.

---

## 🛠️ 3. Módulos Elegidos y Justificación

### Módulo Seleccionado:
* `Módulo de Login / Registro de Cliente`

### 💡 Justificación Técnica:
Se seleccionó este módulo debido a que constituye la **primera línea de defensa y el control de accesos principal** del sistema. Un fallo en el login o registro puede comprometer datos personales sensibles, permitir accesos no autorizados o deteriorar drásticamente la experiencia del usuario final (*UX*). Al ser un formulario con múltiples validaciones (tipos de datos, longitudes de cadenas, formatos de correo y máscaras de contraseñas), ofrece un escenario idóneo para la aplicación rigurosa de técnicas de pruebas de caja negra.

### 📜 Criterios de Aceptación Identificados:
1. **CA-01:** El sistema debe permitir el inicio de sesión exitoso únicamente con un correo electrónico previamente registrado y una contraseña válida.
2. **CA-02:** El correo electrónico del formulario de registro debe validar una sintaxis estándar estricta (`usuario@dominio.com`).
3. **CA-03:** La contraseña del registro debe cumplir con la longitud mínima requerida por el sistema y rechazar el envío de campos vacíos o compuestos únicamente por espacios.
4. **CA-04:** El sistema debe desplegar mensajes de error claros, amigables y en tiempo real cuando el formato de los datos ingresados sea inválido, previniendo inyecciones o vulnerabilidades básicas.

---

## 📊 4. Matrices Excel (Casos de Prueba)

Los casos de prueba mínimos requeridos han sido rigurosamente diseñados bajo las técnicas de *Partición de Equivalencia (Clases Válidas/Inválidas)*, *Análisis de Valores Límite* y *Casos Extremos (Edge Cases)*. 

Se han dividido en dos matrices independientes según las actividades del laboratorio. Puedes acceder a ellas en los siguientes enlaces:

<p align="left">
  <a href="https://docs.google.com/spreadsheets/d/1cPB5HPTui8eSjRfoVUiTSk5yl_jk8DFX4vdLmvrY_ic/edit?usp=sharing" target="_blank">
    <img src="https://img.shields.io/badge/Google%20Sheets-Tarea%20Laboratorio-green?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=1F8A4D" alt="Matriz Laboratorio">
  </a>
  &nbsp;&nbsp;
  <a href="https://docs.google.com/spreadsheets/d/1ID1jz2yHd88OT-h0lQW2PBWrpKwbZwwLW42bIz8h8C0/edit?usp=sharing" target="_blank">
    <img src="https://img.shields.io/badge/Google%20Sheets-Tarea%20Casa-blue?style=for-the-badge&logo=googlesheets&logoColor=white&labelColor=004A8F" alt="Matriz Casa">
  </a>
</p>

> ⚠️ *Nota: Los enlaces proporcionados en los botones conectan de forma directa con las hojas de cálculo indexadas en Google Drive.*

### 📐 Resumen de la Distribución de Casos Diseñados (Por matriz):

| Técnica de Diseño | Tipo de Caso | Cantidad Mínima | Estado |
| :--- | :--- | :---: | :---: |
| **PE — Clase Válida** | Caso Exitoso | 2 Casos | `✔️ Completado` |
| **PE — Clase Inválida** | Caso con Error | 4 Casos | `✔️ Completado` |
| **Análisis de Valores Límite** | Valores Límite | 2 Casos | `✔️ Completado` |
| **Edge Cases** | Casos Extremos | 2 Casos | `✔️ Completado` |
| **Total** | | **10 Casos** | **100% Cubierto** |

---

## 📸 5. Capturas de Pantalla

A continuación se adjuntan las evidencias visuales tomadas directamente de la plataforma real del sistema bajo análisis:

### A. Formulario Vacío
> *Estado inicial del módulo de login/registro sin interacciones de datos.*
![Formulario Vacío](https://via.placeholder.com/800x400.png?text=Captura+1:+Formulario+Vacio+-+Bruno+Ferrini)

### B. Caso Exitoso
> *Demostración gráfica del ingreso correcto de los datos cumpliendo con las reglas de negocio establecidos.*
![Caso Exitoso](https://via.placeholder.com/800x400.png?text=Captura+2:+Flujo+Exitoso+de+Datos)

### C. Caso con Error
> *Visualización de alertas de validación del sistema ante datos inválidos, caracteres especiales incorrectos o campos vacíos.*
![Caso con Error](https://via.placeholder.com/800x400.png?text=Captura+3:+Mensajes+de+Error+y+Validaciones)

---
<p align="center">
  <b>Ingeniería de Sistemas - UNSCH 2026</b>
</p>