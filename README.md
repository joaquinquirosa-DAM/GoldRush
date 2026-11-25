# Gold Rush

Videojoc multijugador 2D per a 2-4 jugadors. Cada partida tindra un mapa aleatori amb 50 monedes; guanya el primer jugador que n'aconsegueixi 15.

## Arquitectura prevista

- `client/`: pagina, estils i codi Phaser. Les escenes separaran la connexio/sala de la partida.
- `server/`: servidor Node.js amb Socket.IO. Gestionara les sales i mantindra l'estat autoritatiu de cada partida.
- `shared/`: noms d'esdeveniments i estructures de missatges acordats entre client i servidor.

El client enviara les intencions de moviment i el servidor validara els moviments i les recollides. El servidor comunicara l'estat resultant a tots els jugadors per evitar que cada client decideixi pel seu compte qui ha recollit una moneda.

## Estructura inicial

```text
client/
  css/
  js/
    scenes/
server/
  src/
    rooms/
shared/
```

## Passos de desenvolupament proposats

1. Preparar la pagina i mostrar una escena Phaser local.
2. Afegir sales, codis d'unio i identificacio/color dels jugadors.
3. Implementar el moviment sincronitzat i la generacio del mapa.
4. Afegir recollida sincronitzada, condicio de victoria i proves amb 2-4 clients.

Encara no s'han instal·lat dependències ni implementat funcions del joc.
