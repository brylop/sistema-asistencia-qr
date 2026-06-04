# 🪪 Sistema de Control de Asistencia con Código QR

![PHP](https://img.shields.io/badge/PHP-8.x-777BB4?logo=php&logoColor=white)
![MySQL](https://img.shields.io/badge/MySQL-8.x-4479A1?logo=mysql&logoColor=white)
![QR](https://img.shields.io/badge/Feature-C%C3%B3digo%20QR-black)
![Licencia](https://img.shields.io/badge/Licencia-MIT-green)

Sistema web para el **control de asistencia y acceso mediante código QR**. Gestiona el
registro de entradas/salidas de empleados, departamentos, incidencias y el control de
visitantes. Construido en **PHP** con patrón **MVC** y base de datos **MySQL**.

## ✨ Características

- **Control de asistencia por QR** — registro de entradas/salidas de empleados mediante código QR.
- **Gestión de empleados** — alta y administración de empleados por departamento.
- **Departamentos** — organización del personal por áreas.
- **Control de visitantes** — registro de visitantes con un portal de auto-registro y bitácora de visitas.
- **Incidencias** — registro y seguimiento de incidencias.
- **Dashboard** — panel con métricas e indicadores de asistencia.
- **Reportes** — generación de reportes de asistencia y visitas.
- **Usuarios y configuración** — autenticación, gestión de usuarios y ajustes del sistema.

## 🛠️ Tecnologías

- **Backend:** PHP (patrón MVC sin framework)
- **Base de datos:** MySQL / MariaDB
- **Frontend:** HTML, CSS, JavaScript
- **Entorno de desarrollo:** Laragon / Apache

## 📋 Requisitos

- PHP 8.0 o superior
- MySQL 8.x o MariaDB
- Servidor web Apache (o [Laragon](https://laragon.org/))

## 🚀 Instalación y configuración

1. **Clonar el repositorio**
   ```bash
   git clone https://github.com/brylop/sistema-asistencia-qr.git
   ```

2. **Crear e importar la base de datos**
   - Crea la base de datos e importa el archivo `.sql` incluido.

3. **Configurar la conexión**
   - Ajusta la configuración de conexión en `app/config/` con tus credenciales de MySQL
     (por defecto: usuario `root`, sin contraseña — Laragon).

4. **Levantar el proyecto**
   - Coloca la carpeta en el directorio web (el punto de entrada está en `public/`).
   - Accede a `?c=Auth&a=login` para iniciar sesión.

## 🔑 Credenciales de demostración

| Usuario | Contraseña   |
|---------|--------------|
| `admin` | `Xvito2013$` |

> Credenciales correspondientes a los datos de ejemplo. Cámbialas antes de cualquier uso real.

## 📂 Estructura del proyecto

```
sistema_acceso/
├── app/
│   ├── config/        # Conexión a la BD
│   ├── controllers/   # Attendance, Employee, Department, Visitor, Incident, Report...
│   ├── libs/          # Librerías auxiliares (incluye generación de QR)
│   ├── models/        # Modelos de datos
│   └── views/         # Vistas por módulo
└── public/            # Punto de entrada público
```

## 📸 Capturas

_Próximamente._

## 👤 Autor

**Brayan Lopez** — [github.com/brylop](https://github.com/brylop)

## 📄 Licencia

Distribuido bajo la licencia **MIT**. Consulta el archivo [LICENSE](LICENSE) para más detalles.
