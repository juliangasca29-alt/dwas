# EncantamientosInfinitos

Plugin para **Paper 26.3**.

**Encantamientos:** cada vez que se usa una herramienta o armadura para lo que está hecha, recibe un encantamiento
aleatorio de los que le son aplicables (si ya lo tiene, sube un nivel). Se puede cambiar a "solo al subir de nivel"
desde la ventana. El nivel máximo real es 255 (límite del juego).

**Sistema de niveles:** cada objeto cuenta sus acciones. El primer nivel pide 5 acciones (5 bloques con un pico) y cada
nivel pide 2 más (configurable). El nivel mejora el material de los objetos del kit.

**Kit inicial:** quien entra por primera vez al mundo recibe pico, hacha, pala y espada de madera y armadura completa de
cuero. Mejoran de material al subir de nivel (madera → piedra → hierro → diamante → netherita; cuero → malla → hierro →
diamante → netherita) conservando sus encantamientos. Los niveles de cada mejora se configuran desde la ventana.

`/encantamientos` (alias `/ench`, solo OP) abre la ventana de control: iniciar/detener, encantar en cada uso, mensajes,
sonido, maldiciones, conflictos, creativo, acciones base y extra, grupos de objetos y niveles de mejora.
Otros subcomandos: `estado`, `activar`, `desactivar`, `info`, `kit [jugador]`, `recargar`.

| Objeto | Cuenta una acción cuando... |
|---|---|
| Pico, hacha, pala, azada, tijeras | rompes un bloque para el que sirven |
| Azada, hacha, pala | aras, pelas un tronco o haces un camino |
| Espada, hacha, maza, lanza, tridente | golpeas a una criatura |
| Arco, ballesta | disparas |
| Tridente | lo lanzas |
| Caña de pescar | pescas algo |
| Tijeras | esquilas |
| Mechero | enciendes fuego |
| Escudo | bloqueas un golpe |
| Armadura y élitros | recibes daño que la armadura afecta |

## Compilar

JDK 25: `gradle build`. El `.jar` queda en `build/libs/`.
O sube el contenido de la carpeta a GitHub y usa el flujo `.github/workflows/build.yml`.
