# -Laboratorio_Crud-Json-Fetch-
---

# 👥 Datos

| Nombre | Cédula | Rol |
|---|---|---|
| Victor Flavio| 8-1043-1371| Backend (PHP/MySQL) |
| Joshua Reyes | 8-1041-2107 | Frontend (HTML/JS/Bootstrap) |
---
## 🛒 CRUD de Productos: Fetch API + PHP OOP + MySQL

Aplicación web para **guardar, editar y buscar productos** desde un formulario dinámico, sin recargar la página. El frontend envía los datos con **Fetch API** y un backend en **PHP orientado a objetos** los procesa con **PDO** sobre **MySQL**, devolviendo siempre respuestas **JSON** que se muestran con **SweetAlert2**.

> Proyecto académico, Universidad Tecnológica de Panamá, Facultad de Ingeniería en Sistemas, Campus Víctor Levis Sasso.
> **Curso:** Desarrollo Web · **Grupo:** 1S3122 · **Instructora:** Ing. Irina Fong · **II Semestre 2026**

---

## 📌 Características Pedidas para el Laboratorio Practico Crud-Fetch

- ✅ **Guardar**, **Modificar** y **Buscar** productos (por código o nombre, en tiempo real).
- 🔀 Lógica centralizada con **`switch`** tanto en PHP (`registrar.php`) como en JavaScript (`script.js`).
- 🧱 **POO en PHP**: clase `DB` (singleton con PDO) y clase `Producto`.
- 🔒 **Seguridad**: consultas preparadas con PDO (previene inyección SQL).
- 🧪 **Validaciones en cliente y servidor** (campos obligatorios, precio > 0, cantidad entera).
- 🚫 **Código único**: restricción `UNIQUE` en la base de datos + validación en PHP con mensaje amigable.
- 📦 Respuestas JSON uniformes: `success`, `message`, `accion`, `errors`.
- 🔔 Alertas de éxito y error con **SweetAlert2**.
- 🎨 Interfaz con **Bootstrap 5**: la tarjeta cambia de **azul (registrar)** a **amarillo pulsante (editar)**, con banner "Editando producto #ID", botón naranja y fila resaltada en la tabla.

---

## 🧰 Tecnologías Implementadas/Usadas

| Capa | Tecnología |
|---|---|
| Frontend | HTML5, CSS3, JavaScript (Fetch API, async/await, FormData) |
| Estilos | Bootstrap 5.3 |
| Alertas | SweetAlert2 v11 |
| Backend | PHP 8+ (POO, PDO) |
| Base de datos | MySQL / MariaDB |
| Servidor local | XAMPP o WampServer |

---

## 📁 Estructura del proyecto

```
crud_productos/
├── index.html            # Formulario, buscador y tabla (Bootstrap)
├── script.js             # Fetch, FormData, switch en JS, SweetAlert2
├── registrar.php         # Controlador: switch($_POST['Accion']) → JSON
├── Modelo/
│   ├── conexion.php      # Clase DB (singleton): insertSeguro, updateSeguro, query
│   └── Productos.php     # Clase Producto: validar, guardar, editar, buscar, existeCodigo
└── database/
    └── productosdb.sql   # Script de creación de la BD y la tabla

```

---

## ⚙️ Procesos para la Instalación

### 1. Requisitos
- XAMPP o WampServer(en nuestro caso usamos WampServer), Apache + MySQL + PHP 8 o superior
- Browser moderno

### 2. Crear la base de datos

En `http://localhost/phpmyadmin` una vez iniciada la sesión, vas a consultas o queries de **SQL**, y ejecuta:

```sql
CREATE DATABASE IF NOT EXISTS crud-api_fetch ;
USE crud-api_fetch ;

CREATE TABLE productos (
  id       INT AUTO_INCREMENT PRIMARY KEY,
  codigo   VARCHAR(20)   NOT NULL UNIQUE,
  producto VARCHAR(100)  NOT NULL,
  precio   DECIMAL(10,2) NOT NULL,
  ADD CONSTRAINT uq_codigo UNIQUE (codigo)
  cantidad INT           NOT NULL
);
```

### 3. Configurar la conexión

En `Modelo/conexion.php` ajusta usuario y contraseña si tu MySQL no usa `root` sin clave:

```php
new PDO("mysql:host=localhost;dbname=productosdb;charset=utf8mb4", "root", "");
```

Si MySQL usa otro puerto (por ejemplo 3307): `host=localhost;port=3307;dbname=productosdb`.

### 4. Ejecutar

Inicia **Apache** y **MySQL** en WAMPServer y abre desde el mismo browser:

```
http://localhost/crud_productos/
```

---

## 🔌 Contrato de la API (`registrar.php`)

Todas las peticiones son `POST` con `multipart/form-data` (FormData) y el campo `Accion` define la operación.

| Accion | Campos enviados | Descripción |
|---|---|---|
| `Guardar` | `Codigo`, `Producto`, `Precio`, `Cantidad` | Inserta un producto nuevo |
| `Modificar` | `id`, `Codigo`, `Producto`, `Precio`, `Cantidad` | Actualiza un producto existente |
| `Buscar` | `texto` (opcional) | Lista o filtra por código/nombre |

**Respuesta exitosa**

```json
{ "success": true, "message": "Producto guardado", "accion": "Guardar", "errors": [] }
```

**Respuesta con errores de validación**

```json
{
  "success": false,
  "message": "Revise los campos",
  "accion": "Guardar",
  "errors": { "Codigo": "Este código ya está registrado" }
}
```

**Respuesta de búsqueda** (incluye `data` con los registros)

```json
{ "success": true, "message": "OK", "accion": "Buscar", "errors": [], "data": [ { "id": 1, "codigo": "P001", "producto": "Mouse", "precio": "20.00", "cantidad": 10 } ] }
```

> Regla importante: `registrar.php` solo imprime `json_encode(...)`, sin `echo`, `var_dump` ni espacios sobrantes, y envía `header("Content-Type: application/json")` al inicio.

---

## 📐 Reglas de negocio

- **Código único**: dos productos no pueden compartir código (se valida en PHP y se garantiza con `UNIQUE` en MySQL). Al editar, el propio producto se excluye de la comprobación.
- **Precio** mayor a 0.
- **Cantidad** entera con `min="0"`: el mismo formulario sirve para Guardar y Modificar, y un producto agotado (cantidad 0) debe poder editarse sin forzar el stock a 1.

---

## 🔄 Flujo de la aplicación

```
Formulario (index.html)
   → script.js: FormData + fetch (POST)
      → registrar.php: switch ($_POST['Accion'])
         → Producto (validar / guardar / editar / buscar)
            → DB (PDO, consultas preparadas) → MySQL
         ← JSON { success, message, accion, errors }
      ← SweetAlert2 + ListarProductos()
```

---

## 🧪 Casos de prueba

| # | Prueba | Resultado esperado |
|---|---|---|
| 1 | Guardar producto válido | Alerta de éxito y fila nueva en la tabla |
| 2 | Enviar formulario vacío | Alerta roja con los errores de cada campo |
| 3 | Precio `0` o negativo | Error "El precio debe ser mayor a 0" |
| 4 | Cantidad decimal o texto | Error de cantidad |
| 5 | Guardar un código repetido | Error "Este código ya está registrado" |
| 6 | Editar y cambiar solo el precio | Actualiza sin error de código duplicado |
| 7 | Editar un producto con el código de otro | Rechazado por código duplicado |
| 8 | Editar con cantidad `0` | Permitido |
| 9 | Buscar por nombre o código | La tabla filtra en tiempo real |
| 10 | Cancelar durante la edición | Formulario limpio y modo azul de registro |

---

## 🛠️ Solución de problemas

| Síntoma | Causa probable | Solución |
|---|---|---|
| `Unexpected token '<'` en consola | PHP imprime un error o HTML antes del JSON | Revisar la pestaña Response en Network (F12) |
| Alerta "Error del servidor" | Excepción en PHP (conexión o SQL) | Mostrar `$e->getMessage()` temporalmente en `registrar.php` |
| `Unknown database 'productosdb'` | La BD no existe | Crearla con el script SQL |
| `Access denied for user 'root'` | Contraseña de MySQL distinta | Ajustar `conexion.php` |
| `could not find driver` | Falta `pdo_mysql` | Activar `extension=pdo_mysql` en `php.ini` y reiniciar Apache |
| El botón Cancelar no responde | Falta el `addEventListener` o el id de algún elemento | Revisar la consola y el final de `script.js` |

---

## Evidencias/Imgs

