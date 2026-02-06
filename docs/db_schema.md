# Esquema inicial de la base de datos

Este documento describe la estructura básica prevista para la base de datos del sistema de reservas de salas.

## Tablas previstas

- **usuarios**
- **salas**
- **reservas**

El detalle completo se definirá en la Tarea 1.

# Esquema de la base de datos

## Entidades principales

### Usuario
- id_usuario (PK)
- nombre_usuario
- email_usuario

### Sala
- id_sala (PK)
- nombre_sala
- capacidad_sala

### Reserva
- id_reserva (PK)
- id_usuario (FK → Usuario)
- id_sala (FK → Sala)
- fecha_reserva
- fecha_inicio_reserva
- fecha_fin_reserva

## Relaciones
- Un usuario puede tener muchas reservas.
- Una sala puede tener muchas reservas.
- Cada reserva pertenece a un usuario y a una sala.

