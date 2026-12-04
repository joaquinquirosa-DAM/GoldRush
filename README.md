# Gold Rush

Videojoc 2D per a 2-4 jugadors. En mode local, explora l'illa amb 50 monedes i arriba a 15 per guanyar. En mode multijugador, juga rondes de 90 segons en una sala amb estat autoritatiu al servidor.

## Arquitectura prevista

- `client/`: pagina, estils i codi Phaser. Les escenes separaran la connexio/sala de la partida.
- `server/`: servidor Node.js amb Socket.IO. Gestionara les sales i mantindra l'estat autoritatiu de cada partida.
- `shared/`: noms d'esdeveniments i estructures de missatges acordats entre client i servidor.

El client envia només les intencions de moviment. El servidor calcula les posicions, genera el mapa de monedes, valida les recollides i manté les puntuacions i la victòria. Tots els jugadors de la sala reben el mateix estat resultant.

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

## Prototip local

El client utilitza Phaser 3 i Vite. Les dependències s'instal·len des de l'arrel del repositori:

```bash
npm install
npm run dev
```

Obre l'adreça local que mostri Vite al navegador (normalment `http://localhost:5173`). Mou el personatge amb WASD o les fletxes; recull 15 monedes per guanyar. El mode local genera 50 monedes en posicions aleatòries.

Per comprovar la compilació de producció:

```bash
npm run build
npm run preview
```

El joc Phaser continua disponible de manera local. El sistema de sales multijugador s'executa a `server/` i comparteix el protocol d'esdeveniments des de `shared/`.

## Sales multijugador

El servidor utilitza Express i Socket.IO. Des de l'arrel del repositori, obre dues terminals:

```bash
# Terminal 1: servidor de sales (http://localhost:3000)
npm run server

# Terminal 2: client web (http://localhost:5173)
npm run dev
```

Al client, prem **Jugar amb amics**. A la primera pestanya, escriu un nom i crea una sala; comparteix el codi que apareix. A la segona pestanya, escriu un altre nom i el mateix codi per entrar. El lobby mostra els jugadors i els seus colors en temps real. Només el master pot iniciar una sala, i calen almenys dos jugadors. Si el master surt abans de començar, el servidor promociona el jugador que queda primer; les sales buides s'eliminen.

Les comprovacions automàtiques de sales i connexions Socket.IO s'executen amb:

```bash
npm test
```

Les sales i les partides es mantenen a la memòria del servidor i desapareixen quan s'atura. A la partida multijugador, mou-te amb WASD o les fletxes: els altres jugadors veuran el moviment, el marcador compartit i les monedes recollides. Cada ronda dura 90 segons i mostra el compte enrere sincronitzat pel servidor. Hi ha 12 monedes simultànies; quan se'n recull una, reapareix una altra després de 3 segons. Guanya immediatament qui arriba a 15; si s'acaba el temps, guanya la puntuació més alta o hi ha empat. El master pot reiniciar la ronda des de la pantalla de resultat. La partida local continua disponible sense crear una sala.

El mapa d'illa, la vegetació, les roques i els cofres es dibuixen amb textures vectorials generades pel joc, sense recursos gràfics externs. En acabar una partida, tothom veu el resultat i les puntuacions finals; el master pot prémer **TORNAR A JUGAR** per iniciar una ronda nova a la mateixa sala. El servidor comprova el rol del master i que la ronda hagi acabat, i envia a tots els clients 12 monedes noves i les posicions reiniciades. Els altres jugadors veuen qui ha començat la ronda. El mode local manté el seu funcionament anterior.

## Passos següents

1. Afegir reconexió a una partida en curs i persistència de sales si cal.
2. Millorar la interpolació visual del moviment segons la latència.
3. Provar partides completes amb 3-4 clients i diferents condicions de xarxa.
