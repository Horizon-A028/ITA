# Operació Nadal · Datathon 2026

Dades de la campanya de Nadal 2025-2026 a Catalunya. Totes les persones, les cartes, els imports, els hàbits i les incidències són ficticis. Els municipis i les comarques són reals; la mostra no és representativa de la població catalana ni de les seves tradicions.

## Què tenim?

| Fitxer | Files | Què representa una fila? |
|---|---:|---|
| `dim_families.csv` | 1.800 | Una família |
| `dim_infants.csv` | 3.090 | Un infant |
| `dim_regals.csv` | 155 | Un regal del catàleg |
| `dim_repartidors.csv` | 6 | Una tradició o repartidor de regals |
| `dim_metodes_entrega.csv` | 7 | Un mètode de lliurament |
| `fact_cartes_desitjos.csv` | 15.229 | Un regal demanat en una carta |
| `fact_entregues.csv` | 16.208 | Una línia d'entrega registrada |

Una carta pot contenir diversos desitjos. Una entrega pot incloure més d'una unitat del mateix regal. Una família pot celebrar més d'una tradició. No totes les entregues provenen d'una carta.

## Com començar

Els fitxers són CSV amb separador de coma, codificació UTF-8 amb BOM, decimals amb punt i dates en format AAAA-MM-DD. Els identificadors són enters, excepte `id_carta`, que és text. Les cel·les buides són valors absents, no necessàriament errors ni zeros.

**Power BI:** importa els set CSV amb l'opció Text/CSV. Comprova els tipus de dades; si cal, assigna els decimals amb una configuració regional que utilitzi el punt com a separador decimal. Revisa les relacions automàtiques i deixa només les indicades a continuació. Utilitza una direcció de filtre simple, des del costat 1 fins al costat N.

**Python:** carrega els fitxers amb `pandas.read_csv`. Explora les columnes, els valors absents i la granularitat de cada taula abans de fer unions. Treballa amb les dimensions compartides per comparar cartes i entregues.

## Relacions del model

| Costat 1 | Costat N |
|---|---|
| `dim_families.id_familia` | `dim_infants.id_familia` |
| `dim_infants.id_infant` | `fact_cartes_desitjos.id_infant` |
| `dim_infants.id_infant` | `fact_entregues.id_infant` |
| `dim_regals.id_regal` | `fact_cartes_desitjos.id_regal` |
| `dim_regals.id_regal` | `fact_entregues.id_regal` |
| `dim_repartidors.id_repartidor` | `fact_cartes_desitjos.id_repartidor_demanat` |
| `dim_repartidors.id_repartidor` | `fact_entregues.id_repartidor` |
| `dim_metodes_entrega.id_metode` | `fact_entregues.id_metode` |

No cal crear una relació activa entre les dues taules de fets. El camp `id_desig_origen` permet investigar entregues concretes i els seus desitjos associats, si ho necessiteu, però no és imprescindible per a l'anàlisi general. Fer un join directe entre cartes i entregues només per infant pot multiplicar files.

## Diccionari de dades

### `dim_families`

| Camp | Tipus / significat |
|---|---|
| `id_familia` | Enter, identificador únic de la família |
| `municipi` | Text, municipi de residència |
| `comarca` | Text, comarca de residència |
| `provincia` | Text, província |
| `pressupost_nadalenc_eur` | Enter, pressupost orientatiu disponible per als regals dels infants presents a la mostra; no és la despesa real |
| `te_llar_de_foc` | Binari, 1 si en té, 0 si no |
| `tipus_habitatge` | Text, pis o casa |
| `tradicio_principal` | Text, tradició principal declarada; no exclou altres tradicions |

### `dim_infants`

| Camp | Tipus / significat |
|---|---|
| `id_infant` | Enter, identificador únic de l'infant |
| `id_familia` | Enter, identificador de la família |
| `nom` | Text, nom fictici |
| `data_naixement` | Data de naixement fictícia |
| `edat` | Enter, edat el 24 de desembre de 2025 |
| `comarca` | Text, comarca de la família |
| `num_germans` | Enter, altres germans de la mateixa família presents al dataset |
| `puntuacio_nadalenca` | Enter de 0 a 100, indicador fictici i humorístic del registre nadalenc |
| `ha_estat_bo` | Binari, classificació fictícia derivada de la puntuació (1 si és igual o superior a 65) |
| `aficio_principal` | Text, principal interès declarat de l'infant |

### `dim_regals`

| Camp | Tipus / significat |
|---|---|
| `id_regal` | Enter, identificador únic del regal |
| `nom_regal` | Text, nom del regal |
| `categoria` | Text, categoria general |
| `subcategoria` | Text, categoria específica |
| `edat_min` | Enter, edat mínima recomanada |
| `edat_max` | Enter, edat màxima recomanada |
| `preu_eur` | Decimal, preu de referència del catàleg en euros |
| `popularitat` | Text, estimació inicial del catàleg (baixa, mitjana o alta); no és un càlcul de les cartes |

### `dim_repartidors`

| Camp | Tipus / significat |
|---|---|
| `id_repartidor` | Enter, identificador únic del repartidor |
| `nom_repartidor` | Text, nom de la tradició o repartidor |
| `tipus_tradicio` | Text, classificació descriptiva |
| `data_principal` | Data de la celebració principal de la campanya simulada |
| `regio_principal` | Text, origen o àmbit de la tradició; els participants viuen a Catalunya |

### `dim_metodes_entrega`

| Camp | Tipus / significat |
|---|---|
| `id_metode` | Enter, identificador únic del mètode |
| `nom_metode` | Text, descripció del mètode |
| `canal` | Text, interior o exterior |
| `franja_horaria` | Text, franja prevista |
| `requereix_llar_de_foc` | Binari, 1 si en requereix, 0 si no |

### `fact_cartes_desitjos`

| Camp | Tipus / significat |
|---|---|
| `id_desig` | Enter, identificador únic del desig |
| `id_carta` | Text, identificador de la carta; es repeteix si té diversos desitjos |
| `data_carta` | Data d'enviament de la carta |
| `id_infant` | Enter, infant que ha demanat el regal |
| `id_regal` | Enter, regal que ha demanat |
| `id_repartidor_demanat` | Enter, destinatari de la carta |
| `prioritat` | Enter, ordre de preferència dins de la carta; 1 és la màxima prioritat |
| `canal_carta` | Text, via d'enviament o comunicació del desig |
| `accepta_substitucio` | Binari, 1 si accepta una alternativa, 0 si no |
| `estat_desig` | Text, estat al sistema: Complert, Substituït o No complert |

Un desig «Complert» té associada una entrega del mateix regal per part del destinatari de la carta. «Substituït» indica que s'ha associat un altre regal al desig. «No complert» significa que no hi ha cap entrega associada al desig en el registre.

### `fact_entregues`

| Camp | Tipus / significat |
|---|---|
| `id_entrega` | Enter, identificador únic de la línia d'entrega |
| `data_entrega` | Data de la celebració a què s'assigna l'entrega en el registre |
| `id_infant` | Enter, infant destinatari |
| `id_regal` | Enter, regal registrat com a entregat |
| `id_repartidor` | Enter, tradició que ha fet l'entrega |
| `id_metode` | Enter, mètode utilitzat |
| `quantitat` | Enter, unitats del mateix regal d'aquesta línia |
| `preu_unitari_eur` | Decimal, preu efectiu per unitat en euros, inclosos possibles descomptes |
| `complert_desig` | Binari, 1 si correspon exactament al desig associat; 0 si és un altre regal o no s'ha associat a un desig |
| `id_desig_origen` | Enter nullable, desig associat a l'entrega; buit quan no n'hi ha cap |
| `retard_min` | Enter nullable, minuts de retard respecte a l'hora prevista; 0 significa sense retard |
| `satisfaccio` | Enter nullable, valoració registrada de l'entrega de l'1 al 10; buit si no hi ha resposta |

## Algunes precaucions útils

- El nombre de cartes no és el mateix que el nombre de desitjos; compteu `id_carta` diferents quan correspongui.
- Per calcular les unitats de regals, sumeu `quantitat`. Per al valor total, multipliqueu `quantitat` per `preu_unitari_eur` a cada línia.
- El pressupost és de tota la família. No el sumeu directament sobre cada línia d'entrega.
- La taxa de compliment dels desitjos té com a denominador els desitjos, no les entregues.
- Reviseu els valors absents i les categories abans d'extreure conclusions.

No hi ha una única anàlisi correcta. Trieu les preguntes que us despertin més curiositat.
