# 🗄️ Estructura y Base de Datos

El modelo de datos de **Training Home** está construido en Django (`core/models.py`) y organizado en tres módulos conceptuales estructurados siguiendo las mejores prácticas de modelado relacional y la **Tercera Forma Normal (3FN)**.

---

## 1. Módulo de Seguridad y Permisos (RBAC)

Extiende la autenticación nativa de Django (`django.contrib.auth.models.User`) mediante un esquema dinámico de perfiles y rutas.

- **`Role`**: Define la jerarquía del perfil (`Admin`, `Entrenador`, `Cliente`).
- **`Profile`**: Modelo intermedio enlazado 1 a 1 (`OneToOneField`) con `User`, al cual pertenece un `Role`.
- **`Route`**: Catálogo de URLs y nodos de la aplicación (`url_rut`, `nombre_rut`, `nodo_rut`, `padre_rut`).
- **`Access`**: Matriz de permisos por perfil y ruta (`inserta_acc`, `update_acc`, `delete_acc` con valores `'S'` / `'N'`).

---

## 2. Módulo de Entrenadores, Clientes y Antropometría

Es el núcleo operativo del sistema.

### `Trainer` (Entrenador)
Almacena datos del preparador físico (nombre, biografía, teléfono, foto de perfil, correo) y se vincula opcionalmente a un `Profile` para permitir inicio de sesión.

### `Client` (Cliente)
Contiene la ficha integral del deportista:
- **Datos Personales:** Nombre, fecha de nacimiento, género, teléfono, foto, dirección.
- **Motivación y Metas:** Objetivos principales/secundarios, razones para entrenar, miedos y observaciones del preparador.
- **Contexto Deportivo:** Deporte practicado, etapa (`Principiante`, `Intermedio`, `Semi-entrenado`, `Entrenado`) y frecuencia semanal.
- **Relaciones:** Se asigna a un `Trainer` específico y se enlaza a un `Profile` de usuario.

### `Measurement` (Mediciones & 3FN)
Almacena controles periódicos antropométricos y marcas de fuerza (1RM). Para cumplir rigurosamente con la **Tercera Forma Normal (3FN)** y evitar redundancias físicas en la base de datos, los valores calculados no se persisten en columnas, sino que se exponen dinámicamente mediante `@property`:

- **Índice de Masa Corporal (IMC):** $\text{IMC} = \frac{\text{peso (kg)}}{\text{talla (m)}^2}$
- **Categoría IMC:** Clasificación según estándares de la OMS (*Bajo peso*, *Normal*, *Sobrepeso*, *Obesidad*).
- **Tasa Metabólica Basal (TMB):** Calculada mediante la fórmula de **Mifflin-St Jeor**:
  $$\text{TMB (Hombres)} = 10 \times \text{peso} + 6.25 \times \text{talla} - 5 \times \text{edad} + 5$$
  $$\text{TMB (Mujeres)} = 10 \times \text{peso} + 6.25 \times \text{talla} - 5 \times \text{edad} - 161$$
- **Gasto Calórico Total (GCT):** Multiplica la TMB por el nivel de actividad física registrado (`activity_level`: 1.2 a 1.9).
- **Marcas RM:** Registro de fuerza máxima estimada en Sentadilla, Press de Banca, Hip Thrust, Remo Vertical y Peso Muerto.

### `ClientImage` (Progreso Visual)
Permite adjuntar fotos periódicas del estado físico del cliente asociando fecha y notas explicativas.

---

## 3. Módulo de Agenda y Disponibilidad

- **`TrainingSession`**: Registra citas individuales vinculando un `Client`, un `Trainer`, `fecha_hora` y `estado` (`Pendiente`, `Realizado`, `Cancelado`).
- **`TrainerSchedule`**: Define la disponibilidad horaria semanal recurrente del entrenador por día de la semana (`0=Lunes` a `6=Domingo`) con horas de inicio y fin.
- **`NotificationLog`**: Auditoría y cola para recordatorios automáticos (programados 12 horas antes de la sesión).

---

## 📐 Diagrama Entidad-Relación (Mermaid)

```mermaid
erDiagram
    User ||--o| Profile : "posee (1:1)"
    Profile }|--|| Role : "pertenece a"
    Profile ||--o{ Access : "tiene matriz"
    Access }|--|| Route : "aplica a"
    Trainer |o--o| Profile : "vinculado a"
    Client |o--o| Profile : "vinculado a"
    Client }o--|| Trainer : "asignado a"
    Client ||--o{ Measurement : "registra mediciones"
    Client ||--o{ ClientImage : "posee fotos"
    TrainingSession }o--|| Client : "atiende a"
    TrainingSession }o--|| Trainer : "impartido por"
    TrainerSchedule }o--|| Trainer : "configura horario"
    NotificationLog }o--|| TrainingSession : "notifica"
```
