# 🔄 Flujos de Usuario y Vistas

La arquitectura web de **Training Home** implementa Vistas Basadas en Clases (*Class-Based Views*) en Django (`core/views.py`), garantizando modularidad, mantenibilidad y navegación adaptativa según el rol autenticado.

---

## 1. Enrutamiento Principal e Inicio (`HomeView`)

Al acceder a la ruta raíz `/`, la vista evalúa automáticamente el perfil del usuario autenticado para realizar una redirección contextual:

- **Administrador / Superuser:** Se le redirige al Dashboard general con métricas globales del gimnasio, resumen de clientes recién registrados y ficha del entrenador principal.
- **Entrenador:** Se le encamina directamente a su agenda diaria de entrenamientos (`TrainerAgendaView`).
- **Cliente:** Redirección automática a su expediente personal (`ClientDetailView`) para consultar evoluciones o a la pantalla de agendamiento (`ClientBookingView`).

---

## 2. Gestión de Expedientes de Clientes

```
[Lista de Clientes] ──► [Detalle / Expediente] ──► [Nueva Medición]
        │                         │
        ├──► [Filtro Búsqueda]    └──► [Galería Fotos Progreso]
        └──► [Archivar / Activar]
```

- **Listado y Búsqueda (`ClientListView`, `ClientArchiveListView`):** Vistas para filtrar clientes activos e inactivos mediante buscador por nombre o correo.
- **Expediente Deportivo (`ClientDetailView`):** Consolida en una sola pantalla:
  - Datos de contacto y perfil de motivación.
  - Histórico antropométrico comparando la medición inicial vs. la más reciente.
  - Gráficos de tendencias de peso y porcentaje graso.
  - Galería visual de fotos de progreso.
- **Creación Inteligente (`ClientCreateView`):** Si quien crea el cliente es un Entrenador, el sistema asigna de forma implícita al entrenador en sesión sin requerir selección manual en el formulario.

---

## 3. Flujo de Citas y Agendamiento de Sesiones

Existen dos pantallas interconectadas para coordinar las sesiones:

### Vista del Cliente (`ClientBookingView`)
1. El cliente selecciona la fecha deseada en el calendario.
2. El sistema calcula en tiempo real los bloques de horario disponibles (08:00 a 20:00) cruzando la disponibilidad configurada en `TrainerSchedule` y descartando horas ya reservadas en `TrainingSession`.
3. Al seleccionar un bloque, se crea una sesión en estado **`Pendiente`**.

### Vista del Entrenador (`TrainerAgendaView`)
- Presenta al preparador un listado cronológico de las sesiones programadas.
- Permite confirmar, marcar como `Realizado` o gestionar cancelaciones de manera rápida.
