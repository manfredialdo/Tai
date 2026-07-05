# Tai
proyecto CRUD


# TAi - Módulo de Facturación y Gestión de Pagos

Este módulo maneja de forma segura, robusta y escalable todo el ciclo de facturación para la plataforma TAi. Permite registrar transacciones, generar facturas en formato digital, consultar el historial de pagos de los usuarios y mantener un control estricto de la base de datos sin sobrecarga de abstracciones.

---

## 🛠️ Tecnologías Utilizadas (Módulo Facturas)

### Backend (API REST)
* **Framework Principal:** Python 3.10+ con **Flask**
* **Controlador de Base de Datos:** `mysql-connector-python` (Driver nativo, consultas SQL puras)
* **Validación de Datos:** Funciones nativas de tipado y manejo seguro de diccionarios en Python.

### Base de Datos
* **Motor:** MySQL 8.0+
* **Arquitectura:** Diseño relacional optimizado con claves foráneas, índices de búsqueda e integridad referencial estricta.

### Frontend (Panel de Facturación Web)
* **Estructura:** HTML5 Semántico y Responsivo.
* **Estilos:** CSS3 puro con variables nativas, arquitectura Flexbox/Grid y Media Queries para adaptabilidad móvil.
* **Lógica e Interacción:** **TypeScript** compilado a JavaScript moderno (ES6), utilizando `fetch` asíncrono para el consumo de la API.

---

## 📂 Arquitectura del Proyecto y Estructura de Archivos

Este módulo se integra dentro de la estructura general en sus secciones correspondientes de backend y frontend web:

```text
tai-travel-ai/
├── backend/
│   ├── db/
│   │   └── schema_facturas.sql     # Script de creación de tablas, índices y restricciones MySQL
│   ├── app/
│   │   ├── __init__.py
│   │   ├── main.py                 # Punto de entrada Flask y registro de Blueprints
│   │   ├── db_config.py            # Context Manager para apertura y cierre seguro de conexiones MySQL
│   │   ├── routes/
│   │   │   ├── __init__.py
│   │   │   └── facturas.py         # Endpoints de facturación (POST, GET, PUT) con SQL puro
│   │   └── services/
│   │       └── query_builder.py    # Sanitización de strings y helpers de escape para SQL
│   ├── requirements.txt            # Incluye flask, flask-cors y mysql-connector-python
│   └── .env.example
│
├── frontend-web/                   # Panel web de administración y consulta de facturas
│   ├── public/
│   │   ├── index.html              # Vista principal del panel de facturas (Responsive)
│   │   └── css/
│   │       └── estilos.css         # Diseño visual adaptable (Grid, Flexbox, Variables CSS)
│   ├── src/
│   │   ├── main.ts                 # Punto de entrada de TypeScript y renderizado dinámico
│   │   ├── api_client.ts           # Gestión de llamadas fetch hacia el backend de Flask
│   │   └── interfaces.ts           # Definición de tipos de TypeScript (Factura, DetalleFactura)
│   ├── tsconfig.json               # Configuración del compilador de TypeScript
│   ├── package.json                # Scripts de compilación de TypeScript (tsc --watch)
│   └── .env.example
