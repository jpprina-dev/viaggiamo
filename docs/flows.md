# Flujos actuales

> Relevado el 2026-12-29 sobre `dev` (`1111d6f`), a partir del código.

Cómo funciona hoy cada recorrido, incluidas sus fallas. El stack y la arquitectura están en [Stack y arquitectura actual](architecture/current-state.md).

## Registro, login y sesión

![Secuencia de registro, login con email, login con Google y pedidos autenticados](architecture/diagrams/flow-auth.svg)

- El JWT dura 30 minutos y no se renueva. Se guarda en `localStorage` y en una cookie de 7 días.
- `middleware.ts` solo comprueba que la cookie exista. La validez del token la decide la API.
- Google crea la cuenta en el momento, o la vincula si ya existía con el mismo email.
- Hay un límite general de 100 pedidos por minuto por IP.

## Publicar un viaje

![Secuencia de publicación de un viaje](architecture/diagrams/flow-publish-trip.svg)

- El conductor necesita un vehículo activo y puede cargarlo desde el mismo asistente.
- Origen y destino salen del catálogo; el viaje guarda una copia de los nombres.
- La API valida el aviso legal, el vehículo, los asientos (capacidad menos el conductor) y el precio. No valida que la fecha sea futura ni que origen y destino sean distintos.

## Buscar un viaje

![Secuencia de búsqueda de viajes](architecture/diagrams/flow-search-trip.svg)

- No requiere login. Compara nombres por similitud y acepta 3 días antes o después de la fecha.
- La relevancia suma cercanía de fecha (40), precio (30) y asientos libres (30). La similitud del texto filtra, pero no puntúa.

## Reservar un asiento

![Secuencia de reserva, decisión del conductor y cancelación](architecture/diagrams/flow-booking.svg)

![Estados de una reserva](architecture/diagrams/booking-states.svg)

| Cambio | Quién | Asientos libres |
|---|---|---|
| `pending` → `accepted` | Conductor | Bajan |
| `pending` → `rejected` | Conductor | Igual |
| `pending` → `cancelled` | Pasajero | Igual |
| `accepted` → `cancelled` | Pasajero | Suben |
| `accepted` → `revoked` | Conductor | Suben |

- Una solicitud `pending` no aparta asientos.
- Cada camino deja un solo registro: `updateBookingStatus` escribe en `booking_audit_logs`; `cancelBooking` y la baja del viaje, en `request_decision_events`.

## Dar de baja un viaje

![Secuencia de baja de un viaje y su efecto en las reservas](architecture/diagrams/flow-delete-trip.svg)

- El viaje no se borra: queda inactivo y sus reservas `pending` y `accepted` pasan a `revoked`.
- El pasajero no recibe aviso y la reserva desaparece de su lista. El chat queda cerrado.
- Completar un viaje existe en la API (`updateTrip`), pero ninguna pantalla lo usa.

## Chat

![Secuencia del chat entre pasajero y conductor](architecture/diagrams/flow-chat.svg)

- El hilo se crea cuando el pasajero abre el chat, no al reservar. El conductor solo puede abrir uno existente, desde una solicitud activa.
- Cierra 24 horas después de la salida, o cuando el viaje se da de baja. Los mensajes viejos se pueden seguir leyendo.
- Si un mensaje parece incluir un teléfono o un email, se entrega igual y se agrega una advertencia por hilo.

## Calificar

El pasajero califica al conductor desde el historial, una vez por reserva. La API también permite que el conductor califique al pasajero, pero no hay pantalla.

## Problemas encontrados

| Problema | Dónde |
|---|---|
| El registro con email falla siempre: el frontend envía `last_name` y `profile_picture`, y la API espera `lastName` y `profilePicture`. Se comprobó contra el esquema. | `frontend/src/lib/auth.ts` |
| Si falla la cancelación de una reserva, la página del viaje igual muestra "cancelada exitosamente". | `useCancelBooking.ts`, `TripDetailsView.tsx` |
| El historial del pasajero queda vacío: busca reservas aceptadas de viajes inactivos, pero la baja las pasa a `revoked`. Sin historial, tampoco se puede calificar. | `resolvers/booking.py`, `resolvers/trip.py` |
| La búsqueda no encuentra localidades de nombre corto elegidas del listado: "Azul, Buenos Aires" no alcanza la similitud mínima con "Azul". Serían unas 89 de 4037, según un cálculo aproximado fuera de PostgreSQL. | `CityAutocomplete.tsx`, `resolvers/trip.py` |
| La búsqueda incluye viajes cuya fecha ya pasó. | `resolvers/trip.py` |
| `averageRating` usa columnas que no existen, así que fallaría al consultarlo. Hoy el frontend no lo pide. | `graphql/types/user.py` |

## Diferencias con la documentación anterior

| Documento | Dice | Hoy |
|---|---|---|
| [data-model.md](architecture/data-model.md) | Seis estados de reserva, con `revalidated` | Son cinco |
| [data-model.md](architecture/data-model.md) | Cada decisión crea un evento | Aceptar, rechazar y revocar escriben solo la auditoría |
| [overview.md](overview.md) | Las solicitudes se actualizan cada 5 segundos | Solo el chat se actualiza solo |
| [overview.md](overview.md) | El conductor puede volver una reserva a `pending` | No existe esa transición |
| [booking-lifecycle.md](booking-lifecycle.md) | `useBookingNotifications` y `NotificationService` | No existen en el código |
| [architecture/overview.md](architecture/overview.md) | La similitud del texto y los índices trigram intervienen en el orden y la búsqueda | No puntúa, y esos índices eran de columnas ya eliminadas |
| [CONTEXT.md](../CONTEXT.md) | Reservar crea el hilo y publica mensajes de sistema | Solo existe la advertencia de contacto |
| [CONTEXT.md](../CONTEXT.md) | No hay cascada al dar de baja un viaje | Las reservas activas pasan a `revoked` |
