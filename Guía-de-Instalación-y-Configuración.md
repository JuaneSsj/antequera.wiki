# 🚀 Guía de Instalación y Configuración

Sigue este procedimiento paso a paso para desplegar y ejecutar el proyecto **Training Home** en tu entorno local de desarrollo.

---

## 📋 Requisitos Previos

- Python 3.10 o superior.
- Servidor de base de datos MySQL (MySQL Server, XAMPP, WAMP o MariaDB).
- Git instalado en el sistema.

---

## 🛠️ Pasos de Instalación

### 1. Clonar el Repositorio

```bash
git clone git@github.com:JuaneSsj/antequera.git
cd antequera
```

### 2. Crear y Activar el Entorno Virtual

**En Windows (PowerShell):**
```powershell
python -m venv venv
.\venv\Scripts\activate
```

**En macOS / Linux:**
```bash
python3 -m venv venv
source venv/bin/activate
```

### 3. Instalar Dependencias

```bash
pip install -r requirements.txt
```

---

## ⚙️ Configuración del Entorno (.env)

Crea un archivo `.env` en la raíz del proyecto con la configuración de tu base de datos y entorno:

```ini
DEBUG=True
SECRET_KEY=tu_clave_secreta_segura
DB_NAME=nombre_base_datos
DB_USER=usuario_base_datos
DB_PASSWORD=contraseña_base_datos
DB_HOST=localhost
DB_PORT=3306
```

---

## 🗄️ Base de Datos y Semillado Inicial

### 1. Aplicar Migraciones

Crea las tablas correspondientes en MySQL:
```bash
python manage.py migrate
```

### 2. Crear Superusuario (Administrador)

Crea la cuenta de acceso inicial al panel de Django Admin:
```bash
python manage.py createsuperuser
```

### 3. Semillado de Rutas y Permisos (`seed_routes.py`)

Para que el sistema de permisos dinámicos y menús por rol funcione correctamente, debes ejecutar el script de semillado:

```bash
python seed_routes.py
```

> **Nota:** Este script registra automáticamente las rutas base del sistema (`/clients/`, `/agenda/`, etc.) y vincula los permisos por defecto a los perfiles correspondientes.

---

## 🏃‍♂️ Ejecución del Servidor

Inicia el servidor de desarrollo de Django:

```bash
python manage.py runserver
```

Accede desde tu navegador web a: [http://127.0.0.1:8000/](http://127.0.0.1:8000/)
