# Introducció
El grup està compost per la Laia Cayuela Nadal (u1979260), en Raúl Jiménez Ayza (u1981148) i la Clara Constans Badosa (u1979264). El treball en grup consta de dos videojocs: **Aterratge afortunat** i **Fly dodging**. Els dos minijocs formen part d'un videojoc anomenat **Espig** ideat a l'assignatura de Disseny conceptual dels videojocs, tracta sobre la notícia que va sortir dels globus espia que va enviar Xina als Estats Units per aconseguir informació.

# Descripció del disseny del joc
* **Aterratge afortunat:** el minijoc es basa a controlar una plataforma que ha de fer aterrar el màxim de globus possibles, s'han d'evitar els míssils que van caient a la vegada que els globus. Amb el pas del temps els míssils i els globus apareixen més ràpidament, i els míssils augmentaran la seva velocitat inicial. El joc té una economia on cada globus que s'aconsegueix aterrar dona certs diners que després es pot invertir en una millora que redueix la freqüència dels míssils. Cada vegada que impacta un míssil en la plataforma el jugador perdrà diners amb la conseqüència que tindrà menys possibilitats de comprar la millora i no poder obtenir tant de punts.

* **Fly dodging:** el minijoc tracta de moure el globus amunt i avall, per evitar míssils que venen des de la dreta de la pantalla, alhora que s'han d'aconseguir els màxims de fitxers possibles. Amb el pas del temps els míssils i els fitxers apareixen més ràpidament, i els míssils augmentaran la seva velocitat inicial. El joc té una economia on cada fitxer que s'aconsegueix dona certs diners que després es pot invertir en una millora que redueix la freqüència dels míssils. Cada vegada que impacta un míssil en el globus el jugador perdrà diners amb la conseqüència que tindrà menys possibilitats de comprar la millora i no poder obtenir tant de punts.

# Descripció de les parts més rellevants de la implementació
## Part artísitca
### Logo
La creació del logo està feta programant amb **SVG**. Primer vam fer el globus que es tracta d'un cercle principal i després per donar-li volum vam fer paths ovalats de diferents tonalitats i li vam aplicar un filtre Gaussià:

	<filter id="borde-difuminat-gran">
		<feGaussianBlur in="SourceGraphic" stdDeviation="3" />
	</filter>

Després per fer la il·luminació hem seguit el mateix procediment, però amb un `stdDeviation` més petit.
Per la plataforma vam fer polígons i es va jugar amb les formes i els colors per poder-hi donar profunditat i volum.
El fitxer està compost per diferents paths per donar-hi la forma i les línies de text.
Finalment, els texts dels noms dels minijocs estan fets amb un textPath per donar-los-hi la curvatura del cercle principal del logo.

Un cop tot estava finalitzat, en les diferents parts dels objectes els hi vam posar la mateixa classe per ajuntar-los i poder fer les animacions per cada un d'ells. En el **CSS** vam crear `@keyframes` per cada objecte i així determinar quina seria l'animació. Un cop totes les animacions estaven fetes vam posar que quan es passés per sobre el logo s'activessin les animacions anteriors en bucle fins que es deixi estar a sobre.

	@keyframes animacioPlataforma {
		0% {
			transform: translateX(0);
		}
		25% {
			transform: translateX(5px);
		}
		50% {
			transform: translateX(0px);
		}
		75% {
			transform: translateX(-4.5px);
		}
		100% {
			transform: translateX(0px);
		}
	}

	svg:hover .plataforma{
		animation: animacioPlataforma 2.5s infinite linear;
	}

### Assets
Els assets dels jocs s'han fet amb un programa de disseny, en aquest cas s'ha fet servir una eina de disseny vectorial com el InkScape. A excepció del globus, tots els assets han estat dibuixats, això es deu a que la imatge que vam trobar era molt representativa de la idea principal que teníem. 
A part dels components que es mouen per pantalla, també s'ha dibuixat el fons del mapa i alguns altres elements que no influeixen a la jugabilitat, com el logo de la millora. 

Un cop finalitzats es van incloure en la carpeta del projecte i es van carregar dins del codi corresponent. 

## CSS
El css ha sigut una part important per poder tenir certa harmonia en totes les pestanyes del joc. S'ha intentat definir un esquema de colors principal per a poder-lo seguir en les diferents pestanyes. També hem acabat tenint moltes classes dins del css ja que s'ha volgut fer una personalització diferent en cada pestanya. Aquest fet també es deu a l'ús del grid, cada classe dins del grid té assignada una posició dins d'aquest. 

A part del grid hem volgut dotar de dinamisme als botons, en aquest cas hem aplicat transformacions quan es passa per sobre i es prem el boto. Tot i això el canvi visual que fa és instantani i no es veu fluid, per a fer-ho només hem hagut de posar la següent línia en el css: `transition: all 0.8s;`. A part també hem jugat amb la paleta de colors quan s'interactua amb aquest

Un altre punt important del css ha sigut definir una font que no hi es dins del sistema. Per a fer-ho hem descarregat la font i l'hem afegit a la carpeta del projecte. Un cop afegida l'hem definit dins del css de la següent manera: 

     @font-face {
   	    font-family: Valo;
 	    src: url(../fonts/Nice\ Sugar.ttf);
     }


## Part programació

A l'hora de fer els diferents jocs ens hem centrat a evitar tindre tot el codi apilonat en la funció create ni update, per això hem separat el codi en diferents funcions, també per tal que sigui més entenedor.

### Aterratge afortunat

En carregar-se el joc el primer que es fa és carregar els diferents assets, una vegada inicia el joc, es busca en el **sessionStorage** el nom del jugador per després poder guardar-lo en les puntuacions i per mostrar-lo en finalitzar la partida.

A continuació es configuren les diferents tecles que fem servir:
1. La tecla d'Esc, per tal d'obrir el menú de pausa li afegim el mètode de showMiniScreen:

    	this.input.keyboard.on('keydown-ESC', this.showMiniScreen, this);

2. La tecla B, per poder comprar la millora tot i que també es crea un botó on podem clicar i fan la mateixa funció:

        this.input.keyboard.on('keydown-B', this.compraMillora, this);

Es creen els textos corresponents a la puntuació i al preu de la millora i després instanciem la plataforma en el centre en eix de les x i en l'eix de les i en un punt una tercera part per sota de la meitat:

        this.plataforma = this.physics.add.sprite(this.cameras.main.centerX, this.cameras.main.centerY + this.cameras.main.centerY / 3, 'plataforma');
        this.plataforma.setImmovable(true);
        this.plataforma.setCollideWorldBounds(true);
        this.plataforma.setInteractive();
        this.plataforma.setScale(0.5)

I associem el moviment del ratolí a una funció, que en aquesta el que fem és dir-li que la posició x de la plataforma equival a la posició x del ratolí, així que cada vegada que es mogui el ratolí el seguirà només en l'eix de les x:

        this.input.on('pointermove', this.movePlataforma, this);

Per tal de gestionar el spawn de globus i míssils es fa mitjançant Esdeveniments, tots dos segueixen la mateixa estructura canviant la respectiva funció, per poder modificar correctament el temps de delayB, el que fem és esborrar l'esdeveniment i crear un de nou amb les mateixes característiques només que amb el delayB modificat:

        this.bombasEvent = this.time.addEvent({
                delay: this.delayB,
                callback: this.createBombas,
                callbackScope: this,
                loop: true
        });

Finalment, creem les col·lisions i el botó per si en comptes de comprar la millora per la tecla B ho pot fer directament amb el botó:

        this.physics.world.setBoundsCollision(true, true, true, false); // Habilita la colisión con los límites del mundo
        this.physics.add.collider(this.plataforma, this.globus, this.handleCollisionG, null, this);
        this.physics.add.collider(this.plataforma, this.bombas, this.handleCollisionB, null, this);
        const button = this.add.sprite(this.cameras.main.centerX , this.cameras.main.height - 200, 'millora');
        button.scaleX = .2;
        button.scaleY = .2;
        button.setInteractive();
        button.on('pointerdown', () => {
			this.compraMillora
        });

Dins la funció update l'únic que fem és comprovar que els objectes no estan fora de pantalla i si estan fora de pantalla els esborrem, també aquest mètode controla el temps que queda per acabar la partida.

Funcions creades pròpies en tenim 11, **compraMillora**, que el que fa és augmentar el temps de delayB, apuja el preu de millora i resta a la puntuació els punts corresponents. **CreateBombas**, instància una bomba en la part superior de la pantalla i en una posició aleatòria en l'eix de les x. **CreateGlobus**, instància un globus en la part superior de la pantalla i en una posició aleatòria en l'eix de les x. **UpdatePuntuacionText **modifica el text de puntuació i **updatePreuText **modifica el text del preu de millora. **HandleCollisionG **i **HandleCollisionB**, controlen la col·lisió de la plataforma amb l'objecte en concret (globus o míssil) i actua en conseqüència eliminant l'objecte col·lidit i apujant o restant punts. **MovePlataforma** modifica la posició de la plataforma. **ShowMiniScreen** crea una nova escena, en concret crea la pantalla de pausa:

        showMiniScreen() {
        // Crea una nueva escena para la minipantalla
                if (!this.scene.isActive('MiniScreen')) {
                var miniScreenScene = this.scene.add('MiniScreen', MiniScreenScene, true);
                // Pausa la escena actual
                this.scene.pause();
                // Deshabilita el procesamiento de entrada de la escena actual
                this.input.enabled = false;
                }
        }

### Fly dodging

En carregar-se el joc el primer que es fa és carregar els diferents assets, una vegada inicia el joc, es busca en el **sessionStorage** el nom del jugador per després poder guardar-lo en les puntuacions i per mostrar-lo en finalitzar la partida.

A continuació es configuren les diferents tecles que fem servir:
1. La tecla d'Esc, per tal d'obrir el menú de pausa li afegim el mètode de showMiniScreen:

    	this.input.keyboard.on('keydown-ESC', this.showMiniScreen, this);

2. La tecla B, per poder comprar la millora tot i que també es crea un botó on podem clicar i fan la mateixa funció:

    	this.input.keyboard.on('keydown-B', this.compraMillora, this);

Ja que el joc es juga fent servir l'espai per moure el globus, vam tindre que desactivar el scroll de la pantalla en pressionar la tecla espai de la següent forma:

    window.addEventListener("keydown", function (e) {
		if (e.code === "Space" && e.target === document.body) {
			e.preventDefault();
		}
	});



### Pantalla pausa


# Conclusions i problemes trobats

## Menu i altres finestres

El menu ha sigut bastant de dur a terme, tot i això vam tenir certes complicacions posant el logo en aquest. Vam intentar posar el fitxer svg com a imatge però aquesta no es mostrava. Una segona alternativa va ser col·locar-ho com a objecte, tot i això tampoc es mostrava. Finalment vam veure que en el fitxer svg no tenia definida una versió ni cap viewBox. Només calia modificar la primera línia, la qual ha acabat sent la següent: `<svg viewBox= "0 0 250 250" xmlns="http://www.w3.org/2000/svg">`

El menú de controls ha quedat molt bé tot i això no s'acaba d'adaptar a la mesura de la pantalla. Al igual que el menú principal, si la pantalla és molt petita aquest no s'acaba d'adaptar a la pantalla de l'usuari. 

# Manual d’usuari
## Menu

| Botons | Funcionalitat |
| ------ | ------------- |
| Games | Desplega dos botons per accedir als jocs: Aterratge Afortunat i Fly Dodging |
| Score Board | Es mostra la taula de puntuació per cada joc |
| How To Play | Explicació de com es juga en cada joc |
| Clear Data | Neteja la memòria del joc |

## Aterratge afortunat
### Informació

| Objecte | Funció | Comportament | Imatge |
| ------- | ------ | ------------ | ------ |
| Plataforma | Objecte a controlar | Es mou horitzontalment | ![Plataforma](https://github.com/Equip-33/Joc-Web/blob/091b5696667abb7258f14b2e7ad1a2a4ec6a9b0c/resources/plataforma.png) |
| Míssil | Objecte a esquivar | Cauen aleatòriament i cada vegada més ràpid. Si xoquen amb la Plataforma es resten **20 punts** | ![Míssil](https://github.com/Equip-33/Joc-Web/blob/d75854f222b82ecaebcc0524c0c274f0aa39c4f1/resources/bomba.png) |
| Globus | Objecte a recollir | Cauen aleatòriament. Si s'agafen amb la Plataforma es sumen **10 punts** | ![Globus](https://github.com/Equip-33/Joc-Web/blob/d75854f222b82ecaebcc0524c0c274f0aa39c4f1/resources/Globo.png) |
| Millora | Objecte a comprar | Quan s'obtenen suficients punts per la seva compra, es pot activar i redueix el nombre de míssils que apareix | ![Millora](https://github.com/Equip-33/Joc-Web/blob/d75854f222b82ecaebcc0524c0c274f0aa39c4f1/resources/Millora.png) |

### Controls
**MOUSE:** En moure el ratolí horitzontalment es mou la plataforma

**B:** Si tens els punts necessaris, es compra la millora

**ESC:** S'obre la pantalla de pausa

## Fly dodging
### Informació

| Objecte | Funció | Comportament | Imatge |
| ------- | ------ | ------------ | ------ |
| Globus | Objecte a controlar| Es mou verticalment | ![Globus](https://github.com/Equip-33/Joc-Web/blob/37b17d4aed92c084ae521408f51677796f04853d/resources/globo.png) |
| Míssil | Objecte a esquivar | Apareixen aleatòriament per la dreta i cada vegada més ràpid. Si xoquen amb el Globus es resten **20 punts** | ![Míssil](https://github.com/Equip-33/Joc-Web/blob/d75854f222b82ecaebcc0524c0c274f0aa39c4f1/resources/bomba.png) |
| Fitxer | Objecte a recollir | Apareixen aleatòriament per la dreta. Si s'agafen amb el Globus es sumen **50 punts** | ![Arxiu](https://github.com/Equip-33/Joc-Web/blob/37b17d4aed92c084ae521408f51677796f04853d/resources/arxiu.png) |
| Núvol | Objecte a esquivar | Apareixen aleatòriament per la dreta. Si el globus es posa en contacte, perds visibilitat | ![Millora](https://github.com/Equip-33/Joc-Web/blob/37b17d4aed92c084ae521408f51677796f04853d/resources/nuvol.png) |
| Millora | Objecte a comprar | Quan s'obtenen suficients punts per la seva compra, es pot activar i redueix el nombre de míssils que apareix | ![Millora](https://github.com/Equip-33/Joc-Web/blob/37b17d4aed92c084ae521408f51677796f04853d/resources/millora.png) |


### Controls
**SPACE:** Puja verticalment la plataforma

**B:** Si tens els punts necessaris, es compra la millora

**ESC:** S'obre la pantalla de pausa