# 🛡️ Roles y Seguridad

El sistema de seguridad de **Training Home** está diseñado en capas profundas para asegurar la confidencialidad de la información de los deportistas y garantizar que cada usuario acceda únicamente a las funcionalidades correspondientes a su nivel de privilegios.

---

## 1. Niveles de Jerarquía de Roles (RBAC)

| Rol | Alcance de Privilegios | Vistas Accesibles |
| :--- | :--- | :--- |
| **Administrador** | Global / Sin restricciones | Dashboard global, gestión de todos los clientes y entrenadores, parametrización de rutas y accesos. |
| **Entrenador** | Operativo asignado | Su agenda de trabajo, disponibilidad horaria, expedientes y mediciones de sus clientes asignados. |
| **Cliente** | Personal / Privado | Ficha personal, histórico de mediciones y gráficos de evolución, agenda de horas con su preparador. |

---

## 2. Mecanismos de Seguridad Implementados

### ⚡ Signal de Asignación Automática (`post_save`)
Al registrar un nuevo `Profile`, la señal `assign_default_access_to_profile` en `core/models.py` consulta las rutas por defecto definidas en `get_default_routes_for_role` y mapea de inmediato la matriz de permisos en la tabla `Access`, evitando la omisión manual de permisos.

### 🛡️ Middleware de Acceso Dinámico (`DynamicAccessMiddleware`)
Ubicado en `core/middleware.py` e integrado en `settings.py`:
1. Intercepta la petición HTTP antes de ejecutar la vista.
2. Consulta en la base de datos si la URL solicitada coincide con una `Route` autorizada en la tabla `Access` para el `Profile` actual.
3. En caso de no contar con permiso de acceso, deniega la ejecución y retorna un error **HTTP 403 Forbidden**.

### 🔒 Aislamiento de Datos por Entrenador (`get_visible_clients`)
En `core/views.py`, la función centralizada `get_visible_clients(user)` filtra todas las consultas de clientes:
- Si el usuario es **Admin** o **Superusuario**, retorna la totalidad de los clientes.
- Si el usuario es **Entrenador**, filtra estrictamente `Client.objects.filter(entrenador_asignado=trainer)`.
- **Protección contra ataques por URL:** Si un entrenador intenta adivinar o escribir directamente la URL del detalle de un cliente asignado a otro entrenador (`/clients/99/`), la consulta falla retornando un error **HTTP 404 Not Found**, previniendo la divulgación no autorizada.

### 📝 Formularios Adaptativos por Contexto (`ClientForm`)
En `core/forms.py`, el formulario de cliente inspecciona el usuario en sesión:
- Para **Entrenadores**, oculta dinámicamente el desplegable `entrenador_asignado` para impedir que seleccionen por error a otro preparador.
- Para **Admins**, el campo permanece visible para permitir reasignaciones entre preparadores.
