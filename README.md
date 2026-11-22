# AdonisJS v4 Architecture & Starter Guide

[![Node.js](https://img.shields.io/badge/Node.js-12%2B-339933?style=flat&logo=node.js&logoColor=white)](https://nodejs.org/)
[![AdonisJS](https://img.shields.io/badge/AdonisJS-v4.1-5A45FF?style=flat&logo=adonisjs&logoColor=white)](https://v4.adonisjs.com/)
[![Lucid ORM](https://img.shields.io/badge/ORM-Lucid%20(ActiveRecord)-blue?style=flat)](https://v4.adonisjs.com/docs/4.1/lucid)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

Guía práctica y plantilla de referencia para el desarrollo de aplicaciones backend robustas en **Node.js** utilizando **AdonisJS v4**, el framework MVC inspirado en los principios arquitectónicos de Laravel y Ruby on Rails.

AdonisJS resuelve el problema de la fragmentación en el ecosistema Node.js ofreciendo una estructura estandarizada con Inversión de Control (IoC), inyección de dependencias, un potente ORM (*Lucid*), migraciones de base de datos y sistema de autenticación integrado.

---

## 🏛️ Componentes Arquitectónicos Clave

1. **Inversión de Control (IoC Container):**
   * Adonis gestiona el ciclo de vida de los servicios mediante enlaces en el contenedor de dependencias, permitiendo resolver modelos y utilidades con sintaxis de namespace limpia (e.g. `use('App/Models/User')`).
2. **Lucid ORM (Active Record):**
   * Mapeo objeto-relacional expresivo para interactuar con bases de datos SQL (MySQL, PostgreSQL, SQLite) con soporte de hooks de modelo, relaciones (hasOne, hasMany, belongsToMany) y transacciones atómicas.
3. **CLI Ace:**
   * Herramienta de línea de comandos para generación de código (*scaffolding*), ejecución de migraciones y tareas programadas.
4. **Pipeline de Middleware & Seguridad:**
   * Protección contra CSRF, cabeceras CORS, prevención de inyecciones SQL y soporte nativo de autenticación basada en sesiones y tokens API / JWT.

---

## 📂 Estructura del Proyecto

```
hello-world-adonis/
├── app/
│   ├── Middleware/        # Interceptores de solicitudes HTTP
│   └── Models/            # Entidades de dominio Lucid (User, Token)
├── config/                # Configuraciones desacopladas (app, auth, database, session, cors)
├── database/
│   └── migrations/        # Control de versiones del esquema de base de datos
├── resources/             # Vistas del motor Edge y assets de frontend
├── start/
│   ├── app.js             # Registro de Service Providers y alias IoC
│   ├── kernel.js          # Pipeline global de middlewares
│   └── routes.js          # Definición de rutas y mapeo a controladores
├── ace                    # Ejecutable CLI de Adonis
├── server.js              # Entrypoint del servidor Node.js
└── package.json
```

---

## 🚀 Inicio Rápido y Configuración Local

### 1. Requisitos Previos
* Node.js v12+ y npm
* CLI global de Adonis:
  ```bash
  npm i -g @adonisjs/cli
  ```

### 2. Instalación
```bash
# 1. Clonar el repositorio
git clone git@github.com:KevinAndrey96/hello-world-adonis.git
cd hello-world-adonis

# 2. Instalar dependencias
npm install

# 3. Configurar entorno
cp .env.example .env
adonis key:generate
```

### 3. Migraciones y Ejecución
```bash
# Ejecutar migraciones de base de datos
adonis migration:run

# Iniciar servidor en modo desarrollo con hot-reload
adonis serve --dev
```
El servidor estará disponible en `http://localhost:3333`.

---

## 🛠️ Comandos Frecuentes de Scaffolding

| Acción | Comando Ace |
|---|---|
| Crear Controlador HTTP | `adonis make:controller User --type http` |
| Crear Modelo con Migración | `adonis make:model Product --migration` |
| Crear Middleware | `adonis make:middleware LogRequest` |
| Revertir Último Lote de Migraciones | `adonis migration:rollback` |

---

## 📄 Licencia
Este proyecto es código abierto bajo la licencia [MIT](LICENSE).

**Autor:** [Kevin Andrey Herrera Silva](https://github.com/KevinAndrey96) · Bogotá, Colombia
