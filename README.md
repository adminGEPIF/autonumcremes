Generador d'Expedients
Aplicació web lleugera (un sol fitxer index.html) pensada per al mòbil, que genera el següent codi d'expedient consultant les capes d'ArcGIS Online corresponents.

Publicada amb GitHub Pages, no necessita servidor ni instal·lació.

Format del codi
AAAA-CCC-XXX
Part	Significat	Exemple
AAAA	Any actual	2026
CCC	Codi de tipologia	TPA
XXX	Número correlatiu (3 xifres)	001
Exemple: 2026-TPA-001

La numeració es reinicia cada any i per a cada tipologia. El primer expedient de l'any de cada tipus és sempre 001.

Tipologies
Codi	Tipologia	Camp del codi	Estat
TPA	Treballs en Punts d'Aigua	id_expedient_pa	✅ Actiu
TFC	Treballs en Camins	id_expedient	✅ Actiu
TFA	Treballs en Àrees	id_expedient	✅ Actiu
EMG	Emergències	_id	✅ Actiu
IND	Incendis	—	⏳ Pendent
CRP	Cremes Prescrites	—	⏳ Pendent
Com funciona
L'usuari tria la tipologia tocant una de les targetes.
En prémer GENERAR, l'aplicació:
Obté un token d'ArcGIS Online (client_credentials).
Localitza automàticament la capa a partir de l'ID de l'element (formulari Survey123 o Feature Service).
Consulta tots els registres on el camp comença per AAAA-CCC- (amb paginació si n'hi ha més de 2.000).
Calcula el número més alt i hi suma 1.
Es mostra el codi nou amb un botó per copiar-lo al porta-retalls.
Afegir o modificar una tipologia
Tota la configuració és a la constant TIPOLOGIES de l'index.html:

const TIPOLOGIES = [
  { codi: "TPA", nom: "Treballs en Punts d'Aigua", icona: "💧", color: "#3da9fc",
    itemId: "916f781dedbc499d9df9e3a2f788425d", camp: "id_expedient_pa" },
  ...
  { codi: "IND", nom: "Incendis", icona: "🔥", color: "#ff7a1a",
    itemId: "", camp: "" }   // pendent
];
Propietat	Descripció
codi	Codi de 3 lletres que apareix al codi d'expedient
nom	Nom que es mostra a la targeta
icona	Emoji de la targeta
color	Color de la targeta i del botó principal
itemId	ID de l'element d'ArcGIS Online (enquesta Survey123 o capa)
camp	Nom del camp on es guarda el codi d'expedient
Per activar Incendis o Cremes Prescrites, només cal omplir itemId i camp.

Disseny
Mobile-first: targetes grans per tocar amb el dit i botó principal fix a la part inferior.
Tema fosc amb el color d'accent de la tipologia seleccionada.
Compatible amb el notch i la barra inferior de l'iPhone (safe-area).
Notificacions flotants i vibració en copiar (si el dispositiu ho permet).
Respecta la preferència de reduir animacions del sistema.
Integració amb el mapa (Arcade)
Al mapa d'ArcGIS Online, la finestra emergent de les capes utilitza un element Arcade amb tres botons:

Botó	Color	Acció
Seguiment de Treballs Diari	🔴 Vermell	Obre l'enquesta de seguiment i hi passa l'id_expedient de l'element seleccionat
Editar Expedient Seleccionat	🟡 Groc	Obre l'enquesta en mode edició (?mode=edit&globalId=...)
Crear Nou Expedient	🔵 Blau	Obre l'enquesta d'expedients en blanc
Requisits perquè l'edició funcioni:

La capa del mapa ha de ser la mateixa on desa l'enquesta.
L'enquesta ha de tenir activada l'edició de respostes (Settings → Collaboration).
La capa ha de permetre l'edició (Update).
Publicació
Puja index.html a l'arrel del repositori.
Ves a Settings → Pages i selecciona la branca main i la carpeta / (root).
L'aplicació quedarà disponible a https://<usuari>.github.io/<repositori>/.
Limitacions
Concurrència: el codi no queda reservat fins que es desa el registre. Si dues persones generen un codi de la mateixa tipologia al mateix moment, poden obtenir el mateix número.
Credencials: l'aplicació utilitza credencials d'aplicació d'ArcGIS (client_id i client_secret) incloses al codi, visibles per a qualsevol persona que obri la pàgina. S'accepta perquè les capes consultades no contenen dades sensibles.
