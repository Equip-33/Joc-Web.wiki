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


## Part programació
### Aterratge afortunat


### Fly dodging


### Pantalla pausa


# Conclusions i problemes trobats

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