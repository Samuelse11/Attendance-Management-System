# Sistema Web de Control de Asistencia

## Descripción

Sistema web desarrollado para registrar la asistencia diaria de alumnos mediante código o selección manual.
Permite a los docentes consultar reportes y estadísticas por alumno o grupo, facilitando el seguimiento académico.


## Funcionalidades principales

* Registro de asistencia diaria
* Selección manual o por código
* Reportes por alumno y grupo
* Estadísticas de asistencia
* Exportación de reportes (CSV, PDF o Excel)
* Envío de correos (simulados o reales)
* Autenticación de usuarios
* Roles (administrador / usuario)

##  Tecnologías utilizadas

* **Frontend:**
  * HTML5 (estructura semántica)
  * CSS3 (diseño responsivo)
  * JavaScript (DOM, validaciones, AJAX)

* **Backend:**
  * Node.js
  * Express.js

* **Base de datos:**

  * MySQL

## Características técnicas

* Formularios dinámicos con validaciones en cliente
* Comunicación asíncrona con AJAX
* Arquitectura basada en rutas y controladores
* CRUD completo en base de datos
* Control de acceso mediante autenticación y roles
* Diseño responsivo adaptable a distintos dispositivos

##  Base de datos

El sistema utiliza una base de datos relacional en MySQL.

Incluye:

* Script `schema.sql` con la estructura de tablas
* Relaciones entre entidades (alumnos, grupos, asistencia, usuarios)


## Despliegue

El sistema fue desplegado utilizando Ngrok para pruebas remotas.

## Funcionalidades destacadas

* Registro de asistencia
* Panel de reportes
* Gestión de usuarios
* Conexión en tiempo real con la base de datos

## 📌 Notas

Este proyecto fue desarrollado como parte de una práctica académica, integrando conocimientos de desarrollo web full stack.
