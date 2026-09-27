# 🏋️‍♂️ Training Home - Wiki del Proyecto

Bienvenido a la Wiki oficial de **Training Home**, un sistema de gestión web desarrollado en **Django** para la administración integral de gimnasios, entrenadores personales, seguimiento antropométrico de clientes y agendamiento de sesiones.

---

## 📌 Navegación Rápida

| Sección | Descripción |
| :--- | :--- |
| 🚀 **[Guía de Instalación y Configuración](Guía-de-Instalación-y-Configuración)** | Pasos para clonar, configurar entorno virtual, base de datos MySQL y semillado inicial. |
| 🗄️ **[Estructura y Base de Datos](Estructura-y-Base-de-Datos)** | Explicación detallada de los modelos de datos, relaciones ER, propiedades calculadas (3FN) y agenda. |
| 🔄 **[Flujos de Usuario y Vistas](Flujos-de-Usuario-y-Vistas)** | Explicación del enrutamiento inteligente por rol, gestión de expedientes y agendamiento de citas. |
| 🛡️ **[Roles y Seguridad](Roles-y-Seguridad)** | Sistema de permisos dinámicos (RBAC), Middleware de acceso, aislamiento de datos y Signals. |

---

## 🛠️ Stack Tecnológico

- **Backend:** Python 3.10+ / Django 5.x
- **Base de Datos:** MySQL
- **Frontend:** Django Templates (HTML5 / CSS3 / JS)
- **Seguridad:** Control de Acceso Basado en Roles (RBAC) dinámico + Middleware personalizado
- **Seguimiento Antropométrico:** Cálculo en tiempo real de IMC, TMB (Mifflin-St Jeor) y GCT

---

## 🎯 Características Principales

1. **Multi-Rol Inteligente:** Redirección automática según el tipo de usuario (Administrador, Entrenador, Cliente).
2. **Expediente Deportivo Completo:** Medidas corporales, cálculo automático de indicadores de salud, marcas de fuerza (1RM) e historial de fotos de progreso.
3. **Agendamiento y Citas:** Reserva de horas por parte del cliente según disponibilidad del entrenador y agenda organizada para el preparador.
4. **Aislamiento Estricto de Datos:** Un entrenador solo puede visualizar y editar a los clientes que tiene asignados (resguardo vía 404).
