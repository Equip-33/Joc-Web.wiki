# Introducció
El grup està compost per la Laia Cayuela Nadal (u1979260), en Raúl Jiménez Ayza (u1981148) i la Clara Constans Badosa (u1979264). El treball en grup consta de dos videojocs: **Aterratge afortunat** i **Fly dodging**. Els dos minijocs formen part d'un videojoc anomenat **Espig** ideat a l'assignatura de Disseny conceptual dels videojocs, tracta sobre la notícia que va sortir dels globus espia que va enviar Xina als Estats Units per aconseguir informació.

# Descripció del disseny del joc
* **Aterratge afortunat:** el minijoc es basa a controlar una plataforma que ha de fer aterrar el màxim de globus possibles, s'han d'evitar els míssils que van caient a la vegada que els globus. Amb el pas del temps els míssils i els globus apareixen més ràpidament, i els míssils augmentaran la seva velocitat inicial. El joc té una economia on cada globus que s'aconsegueix aterrar dona certs diners que després es pot invertir en una millora que redueix la freqüència dels míssils. Cada vegada que impacta un míssil en la plataforma el jugador perdrà diners amb la conseqüència que tindrà menys possibilitats de comprar la millora i no poder obtenir tant de punts.

* **Fly dodging:** el minijoc tracta de moure el globus amunt i avall, per evitar míssils que venen des de la dreta de la pantalla, alhora que s'han d'aconseguir els màxims de fitxers possibles. Amb el pas del temps els míssils i els fitxers apareixen més ràpidament, i els míssils augmentaran la seva velocitat inicial. El joc té una economia on cada fitxer que s'aconsegueix dona certs diners que després es pot invertir en una millora que redueix la freqüència dels míssils. Cada vegada que impacta un míssil en el globus el jugador perdrà diners amb la conseqüència que tindrà menys possibilitats de comprar la millora i no poder obtenir tant de punts.

# Descripció de les parts més rellevants de la implementació
## Part artísitca
### Logo
Per la creació del logo, primer vam fer un cercle principal i després per donar-li volum es van fer path ovalats de diferents tonalitats i se li va aplicar un filtre:

	<filter id="borde-difuminat-gran">
		<feGaussianBlur in="SourceGraphic" stdDeviation="3" />
	</filter>

Després per fer la iluminació hem seguit el mateix procediment, però amb un `stdDeviation` més petit.

### Assets


## Part programació

# Conclusions i problemes trobats

# Manual d’usuari

