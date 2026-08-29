# Política de privacidad

_Última actualización: 2026-08-29_

Esta aplicación OAuth ("la app") existe únicamente para uso personal del
propietario de la cuenta `manuartia@gmail.com`.

## Qué hace

La app permite que el programa cliamp, ejecutándose localmente en el equipo
del propietario, se autentique contra la cuenta de Google del propietario y
acceda a datos de **YouTube / YouTube Music** de esa misma cuenta (biblioteca,
listas de reproducción y "me gusta") mediante la API oficial de YouTube.

## Datos que se tratan

- Tokens de OAuth emitidos por Google para la cuenta del propietario.
- Metadatos de reproducción (títulos, artistas, identificadores de pista)
  devueltos por la API de YouTube.

## Dónde se guardan

Los tokens y la caché se almacenan **solo en el disco local** del equipo del
propietario, en `~/.config/cliamp/`. No se envían a ningún servidor de
terceros ni del desarrollador.

## Con quién se comparten

Con nadie. No hay analítica, no hay telemetría, no hay venta ni cesión de
datos. La app no recopila información de otras personas.

## Retención y borrado

El propietario puede revocar el acceso en cualquier momento desde
<https://myaccount.google.com/permissions> y borrar los tokens eliminando el
directorio `~/.config/cliamp/`.

## Contacto

manuartia@gmail.com
