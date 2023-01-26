## Capçaleres dels mètodes i descripció

static int mostrarIGestionarMenu(); 
return opcioMenu;
Mètode que serveix per mostrar el menú amb les diferents opcions que té el programa, i que retorna l’opció triada per l’usuari (1 = Jugar / 0 = Sortir).

static int demanarDificultat();
return opcioDificultat;
Mètode que serveix per demanar el nivell a l’usuari, i ens retorna la dificultat triada (1 = Fàcil / 2 = Intermig / 3 = Difícil).

static boolean[][] crearTaulellSegonsDificultatM(int dificultat);
return taulellM;
Mètode que ens serveix per inicialitzar el taulell de mines segons el nivell de dificultat triat que li passem per paràmetre (el nivell determina el tamany del taulell i el nombre de mines que hi haurà), i ens retorna el taulell de mines (array de dues dimensions per representar una quadrícula).
Des d’aquest mètode cridem el mètode “crearTaulellM” (ja que aquest mètode necessita les dades de la dificultat per generar tantes mines i caselles com li pertoca per la dificultat triada pel jugador).

static boolean[][] crearTaulellM(int mines, int mida);
return taulellM;
Mètode que ens serveix per crear el taulell de mines, rebent per paràmetre el número de mines i la mida del taulell. Amb un random col·loquem les mines al taulell, detectant que no es col·loqui més d’una bomba a la mateixa posició. Ens retorna el taulell amb tantes mines i tantes caselles com li pertoca per la dificultat.


static boolean[][] crearTaulellSegonsDificultatJ(int dificultat);
return taulellJ;
Mètode que ens serveix per inicialitzar el taulell del jugador segons el nivell de dificultat triat que li passem per paràmetre (que determina el tamany del taulell), i ens retorna el taulell del jugador (array de dues dimensions per representar una quadrícula).
Des d’aquest mètode cridem el mètode “crearTaulellJ” (ja que aquest mètode necessita les dades de la dificultat per generar tantes caselles com li pertoca per la dificultat triada pel jugador).

static boolean[][] crearTaulellJ(int mida);
return taulellJ;
Mètode que ens serveix per crear el taulell del jugador, rebent per paràmetre la mida del taulell. Ens retorna el taulell amb tantes caselles com li pertoca per dificultat.
static boolean jugar(boolean[][] taulellJ, boolean[][] taulellM);
return true;
Mètode que inclou altres mètodes dins seu. Al main li serveix per determinar si la persona ha guanyat (retorna true) o quan ha perdut (retorna false), gràcies al càlcul que fa de caselles disponibles (caselles sense bombes que no han estat jugades prèviament).

static void dibuixarTaulellJ(boolean[][] taulellJ);
Mètode que serveix per mostrar el taulell al jugador. A l’hora de representar-ho inicialitzem el taulell amb O i a cada jugada, si no hi ha bomba, es dibuixa un # a la casella indicada pel jugador. El cridem abans que el jugador faci una jugada.

static void dibuixarTaulellJ(boolean[][] taulellM);
Mètode que serveix per mostrar el taulell de mines (la solució del joc). A l’hora de representar-ho marquem amb “O” les caselles on no hi ha bombes, i amb “X” les caselles on hi ha bombes. El cridem quan el jugador perd, que aleshores li mostrem el taulell amb la solució.

static int[] demanarCoordenades(int mida);
return new int[]{coorX - 1, coorY - 1};
Mètode que serveix per demanar a l’usuari les coordenades de X i Y. Retorna un array d’enters amb la correcció de -1 per quadrar amb la posició del llenguatge màquina (1 = posició 0 per la màquina).
