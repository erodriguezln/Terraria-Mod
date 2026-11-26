# bGamesMod

Mod de Terraria para **tModLoader**, adaptado para integrarse con **LifeSync-Games (LSG) Client**. Recibe solicitudes de canje de la aplicación local y aplica las recompensas como mejoras dentro del juego.

## Cambios en esta versión

- Se eliminaron las interfaces originales del juego. LSG Client y su interfaz superpuesta ahora gestionan la autenticación, las consultas de perfil, los puntos y los canjes de recompensas.
- Se añadió un servidor HTTP local en `http://localhost:7878`:
  - `GET /health` informa si el servidor está disponible y si el juego está listo para recibir recompensas.
  - `POST /reward` recibe una solicitud de canje que incluye un `reward_id`.
- Se añadió una cola concurrente para procesar las recompensas en el hilo principal del juego. El servidor solo confirma el canje después de aplicar la recompensa.

## Requisitos

- Terraria con tModLoader.
- LSG Client para gestionar la autenticación, los puntos y los canjes de recompensas.

## Uso

Activa el mod en tModLoader y entra en un mundo con un personaje activo. Usa LSG Client o su interfaz superpuesta para canjear recompensas.

El mod aplica las mejoras correspondientes en Terraria. La autenticación y la gestión de puntos se realizan fuera del juego.

## Registro de mecánicas en LifeSync-Games

Si las mecánicas del mod aún no están registradas en LifeSync-Games, usa el archivo [`mechanics.json`](mechanics.json), en la raíz del repositorio, como cuerpo de la solicitud a `mechanics/bulk`. Si solo faltan algunas, envía únicamente las entradas que falten.

## Créditos

Desarrollado originalmente por [Claudio Muñoz](https://github.com/clmunozm/bGames-Terraria).
