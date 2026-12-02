---
kernelspec:
  name: python
  display_name: Python 3
---

# GeoGebra: Uvod

:::{code-cell} python
:tags: remove-input
import IPython.display as display
from IPython.display import IFrame
:::

:::{admonition} Cilji poglavja
:class: tip
Po tem poglavju boste znali:

- izbrati ustrezno aplikacijo GeoGebre in se prijaviti s svojim računom,
- se znajti v vmesniku GeoGebre Classic (prikazi, pogledi, meni, orodjarna),
- konstrukcije ustvarjati z orodji in z ukazi,
- objektom spreminjati slog, oznake in napise,
- s testom vlečenja odkrivati lastnosti geometrijskih konstrukcij,
- razlikovati med prostimi in odvisnimi objekti ter objekte prikazovati s potrditvenim poljem.

Predvideni čas: 3 do 4 pedagoške ure.
:::

## Kaj je GeoGebra?

[GeoGebra](https://www.geogebra.org/) je brezplačno dinamično matematično orodje, ki omogoča raziskovanje in vizualizacijo različnih matematičnih konceptov.

Danes je GeoGebra popoln paket za učenje in poučevanje matematike. Ponuja različne aplikacije, ki pokrivajo področja, kot so geometrija, algebra, statistika in analiza.
Vse te aplikacije lahko namestimo na svojo napravo ali jih uporabljamo prek spleta:

- [Scientific Calculator](https://www.geogebra.org/scientific): za izračune z ulomki, statistiko in osnovnimi matematičnimi funkcijami.
- [Graphing Calculator](https://www.geogebra.org/graphing): za risanje grafov funkcij in enačb.
- [Geometry](https://www.geogebra.org/geometry): za dinamične geometrijske konstrukcije v ravnini.
- [3D Calculator](https://www.geogebra.org/3d): za raziskovanje teles in ploskev v prostoru.
- [CAS Calculator](https://www.geogebra.org/cas): za simbolno računanje in reševanje enačb.
- [Calculator Suite](https://www.geogebra.org/calculator): združuje vse zgornje kalkulatorje v eni aplikaciji. Idealna je za učence in dijake.
- [GeoGebra Classic](https://www.geogebra.org/classic): vse-v-enem aplikacija s tradicionalnim vmesnikom GeoGebre, ki združuje vse zgoraj omenjene funkcije. Idealna je za avtorje učnih gradiv.

Katere možnosti ponuja posamezna aplikacija, je navedeno v [Tabeli %s](#tab_geogebra-apps).

:::{list-table} Primerjava aplikacij GeoGebre
:header-rows: 1
:label: tab_geogebra-apps

* - Možnost / aplikacija
  - Scientific
  - Graphing
  - Geometry
  - 3D
  - CAS
  - Suite
  - Classic
* - Numerični izračuni
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
* - Funkcije
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
* - Operacije z ulomki
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
* - Grafično prikazovanje
  -
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
* - Drsniki
  -
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
* - Vektorji in matrike
  -
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
  - ✓
* - Tabele vrednosti
  - ✓
  - ✓
  -
  -
  - ✓
  - ✓
  - ✓
* - Geometrijske konstrukcije
  -
  - ✓
  - ✓
  - ✓
  -
  - ✓
  - ✓
* - 3D prikazovanje
  -
  -
  -
  - ✓
  -
  - ✓
  - ✓
* - Verjetnost in statistika
  -
  -
  -
  -
  -
  - ✓
  - ✓
* - Odvodi in integrali
  -
  -
  -
  - ✓
  - ✓
  - ✓
  - ✓
* - Reševanje enačb
  -
  -
  -
  - ✓
  - ✓
  - ✓
  - ✓
* - Simbolno računanje
  -
  -
  -
  - ✓
  - ✓
  - ✓
  - ✓
* - Preglednice
  -
  - ✓
  -
  -
  - ✓
  - ✓
  - ✓
:::

Upoštevajte, da GeoGebra svoje aplikacije redno posodablja, zato se lahko te možnosti sčasoma spremenijo. Aktualno primerjavo najdete na [strani za prenos](https://www.geogebra.org/download) GeoGebre.

V nadaljevanju bomo uporabljali predvsem [GeoGebro Classic](https://www.geogebra.org/classic), saj omogoča uporabo vseh orodij na enem mestu.

## Kako začnemo z GeoGebro?

GeoGebro lahko uporabljamo na dva načina: prek spletnega brskalnika ali z namestitvijo aplikacije na računalnik (ali telefon oz. tablico).

V obeh primerih bomo uporabljali račun GeoGebra, ki nam omogoča shranjevanje naših konstrukcij v oblak in dostop do njih od koderkoli.

:::{exercise}
:label: ex_GeogebraAccount
Ustvarite račun GeoGebra.
:::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

:::{solution} ex_GeogebraAccount
:class: tip dropdown
1. Obiščite [spletno stran GeoGebre](https://www.geogebra.org/).
2. Kliknite na gumb "Sign in" (prijava) v zgornjem desnem kotu strani.
3. Izberite "Create account" (ustvari račun).
4. Izberite način registracije (z e-pošto ali z obstoječim računom, npr. Google, Microsoft, Office 365).
:::

Zdaj imate dve možnosti za začetek uporabe GeoGebre:

1. **Uporaba spletnega brskalnika**:
   - Obiščite [GeoGebro Classic](https://www.geogebra.org/classic).
   - Kliknite na gumb <img src="./geogebra/images/16px-Menu-button-open-menu.svg.png" class="inline" width="22px"> _Menu_ v zgornjem desnem kotu.
   - Prijavite se s svojim računom s klikom na <img src="./geogebra/images/16px-Menu-signin.png" class="inline" width="22px"> _Sign in_.
2. **Namestitev aplikacije**:
   - Prenesite aplikacijo GeoGebra Classic za svoj operacijski sistem z [uradne strani za prenos](https://geogebra.github.io/docs/reference/en/GeoGebra_Installation/#_geogebra_classic_6).
   - Namestite aplikacijo in jo odprite.
   - Prijavite se s svojim računom s klikom na gumb <img src="./geogebra/images/16px-Menu-button-open-menu.svg.png" class="inline" width="22px"> _Menu_ v zgornjem desnem kotu in nato na <img src="./geogebra/images/16px-Menu-signin.png" class="inline" width="22px"> _Sign in_.

Ko odprete GeoGebro in se prijavite, boste videli glavno delovno okolje. Privzeto se odpre prikaz <img src="./geogebra/images/40px-Menu_view_algebra.svg.png" class="inline" width="22px"> _Graphing_ (risanje grafov), ki omogoča risanje grafov funkcij in geometrijskih objektov. Vidite ga tudi spodaj:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/bmkqk4ju/width/1280/height/720/border/3C82F6/sfsb/true/smb/true/stb/true/stbh/true/ai/true/asb/true/sri/true/rc/true/ld/true/sdz/true/ctl/true/szb/true", width="600", height="340px", allowfullscreen=True)
:::

:::{note} Opomba
Prikaz <img src="./geogebra/images/40px-Menu_view_algebra.svg.png" class="inline" width="22px"> _Graphing_ je le eden od več _prikazov_ (ang. _perspectives_), ki jih ponuja GeoGebra Classic. Prikazi ustrezajo posameznim aplikacijam GeoGebre, zato lahko v GeoGebri Classic pripravimo gradiva za katero koli od njih.
Prikaz zamenjamo s klikom na gumb <img src="./geogebra/images/16px-Menu-button-open-menu.svg.png" class="inline" width="22px"> _Menu_ v zgornjem desnem kotu in nato na <img src="./geogebra/images/16px-Menu-perspectives.svg.png" class="inline" width="22px"> _Perspectives_.
:::

Vsak prikaz je sestavljen iz _pogledov_ (ang. _views_).
Poglede lahko dodamo ali odstranimo glede na naše potrebe s klikom na gumb <img src="./geogebra/images/16px-Menu-button-open-menu.svg.png" class="inline" width="22px"> _Menu_ v zgornjem desnem kotu in nato na <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> _View_.
Na voljo so naslednji pogledi:

- <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> _Algebrsko okno_ (ang. _Algebra_),
- <img src="./geogebra/images/16px-Menu_view_cas.svg.png" class="inline" width="22px"> _Simbolno računanje_ (ang. _CAS_),
- <img src="./geogebra/images/16px-Menu_view_graphics.svg.png" class="inline" width="22px"> _Risalna površina_ (ang. _Graphics_),
- <img src="./geogebra/images/16px-Menu_view_graphics2.svg.png" class="inline" width="22px"> _Risalna površina 2_ (ang. _Graphics 2_),
- <img src="./geogebra/images/16px-Perspectives_algebra_3Dgraphics.svg.png" class="inline" width="22px"> _Risalna površina 3D_ (ang. _3D Graphics_),
- <img src="./geogebra/images/16px-Menu_view_spreadsheet.svg.png" class="inline" width="22px"> _Preglednica_ (ang. _Spreadsheet_),
- <img src="./geogebra/images/16px-Menu_view_probability.svg.png" class="inline" width="22px"> _Računanje verjetnosti_ (ang. _Probability Calculator_).

Druge možnosti v meniju <img src="./geogebra/images/16px-Menu-button-open-menu.svg.png" class="inline" width="22px"> _Menu_ omogočajo dostop do različnih orodij in nastavitev GeoGebre:

- <img src="./geogebra/images/16px-Menu-file.svg.png" class="inline" width="22px"> _Datoteka_ (ang. _File_): ustvarjanje, odpiranje, shranjevanje in izvoz datotek.
- <img src="./geogebra/images/16px-Menu-edit.svg.png" class="inline" width="22px"> _Uredi_ (ang. _Edit_): razveljavi, ponovi, kopiraj, prilepi in druge osnovne funkcije urejanja.
- <img src="./geogebra/images/16px-Menu-options.svg.png" class="inline" width="22px"> _Nastavitve_ (ang. _Settings_): prilagajanje nastavitev GeoGebre, kot so jezik, velikost pisave in druge možnosti.
- <img src="./geogebra/images/16px-Menu-tools.svg.png" class="inline" width="22px"> _Orodja_ (ang. _Tools_): prilagajanje orodjarne in ustvarjanje lastnih orodij.
- <img src="./geogebra/images/24px-Menu-help.svg.png" class="inline" width="22px"> _Pomoč_ (ang. _Help and Feedback_): dostop do dokumentacije, vadnic in podpore skupnosti GeoGebra.
- <img src="./geogebra/images/24px-Menu-account.png" class="inline" width="22px"> _Račun_ (ang. _Account_): prijava v račun GeoGebra in odjava iz njega.

:::{note} Opomba
GeoGebro lahko uporabljamo tudi v slovenščini: preveden je vmesnik, prevedeni so tudi ukazi. Žal pa dokumentacija ukazov (ki jih uporabljamo za ustvarjanje gradiv) v slovenščini ne obstaja. Zato bomo vmesnik ohranili v angleščini. Upoštevajte pa, da lahko jezik spremenite v meniju <img src="./geogebra/images/16px-Menu-options.svg.png" class="inline" width="22px"> _Settings_, če želite GeoGebro uporabljati z otroki ali učenci.
:::

Poleg gumba <img src="./geogebra/images/16px-Menu-button-open-menu.svg.png" class="inline" width="22px"> _Menu_ so pomembni deli vmesnika tudi:

:::{list-table}

* - _Orodjarna_ (ang. _Toolbar_)
  - <img src="./geogebra/images/344px-Toolbar-Graphics.png" class="inline">
* - _Vrstica za zamenjavo sloga_ (ang. _Style Bar_)
  - <img src="./geogebra/images/40px-Stylingbar_icon_graphics.svg.png" class="inline" width="24px">
* - _Razveljavi_ (ang. _Undo_)
  - <img src="./geogebra/images/24px-Menu-edit-undo.svg.png" class="inline" width="24px">
* - _Ponovi_ (ang. _Redo_)
  - <img src="./geogebra/images/24px-Menu-edit-redo.svg.png" class="inline" width="24px">
:::

## Orodja

GeoGebra ponuja širok nabor orodij za ustvarjanje in spreminjanje matematičnih objektov. Orodja so dostopna v _orodjarni_ (ang. _Toolbar_), ki je običajno na vrhu zaslona.
Orodjarna je odvisna od izbranega prikaza in pogleda, saj ponuja orodja, ki ustrezajo kontekstu.
Za zdaj bomo spoznali nekaj osnovnih orodij, ki jih GeoGebra Classic ponuja, ko delamo v pogledu <img src="./geogebra/images/16px-Menu_view_graphics.svg.png" class="inline" width="22px"> _Graphics_:

:::{image} ./geogebra/images/344px-Toolbar-Graphics.png
:alt: Orodjarna risalne površine z ikonami za premikanje, točke, premice, posebne premice, mnogokotnike, krožnice, stožnice, merjenje, transformacije, posebne objekte in splošna orodja.
:::

Vsaka ikona v orodjarni predstavlja skupino orodij. Ko kliknemo nanjo, se odpre seznam vseh orodij v skupini.
V nadaljevanju opisujemo nekatera najpogosteje uporabljena orodja, celoten seznam orodij pa najdete v [dokumentaciji GeoGebre](https://geogebra.github.io/docs/manual/en/).

::::{dropdown} <img src="./geogebra/images/32px-Mode_move.svg.png" class="inline" width="22px"> Premikanje
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_move.svg.png" class="inline" width="22px">
  - _Izbira in premikanje_ (ang. _Move_)
  - Omogoča izbiro in premikanje objektov na risalni površini.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_point.svg.png" class="inline" width="22px"> Točke
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_point.svg.png" class="inline" width="22px">
  - _Točka_ (ang. _Point_)
  - Ustvari točko na izbranem mestu.
* - <img src="./geogebra/images/32px-Mode_pointonobject.svg.png" class="inline" width="22px">
  - _Točka na objektu_ (ang. _Point on Object_)
  - Ustvari točko, ki leži na izbranem objektu, npr. na premici ali krožnici.
* - <img src="./geogebra/images/32px-Mode_intersect.svg.png" class="inline" width="22px">
  - _Presečišče_ (ang. _Intersect_)
  - Ustvari presečišče (ali presečišča) dveh izbranih objektov.
* - <img src="./geogebra/images/32px-Mode_midpoint.svg.png" class="inline" width="22px">
  - _Razpolovišče ali središče_ (ang. _Midpoint or Center_)
  - Ustvari razpolovišče daljice (ali dveh točk) ali središče krožnice oz. stožnice.
* - <img src="./geogebra/images/32px-Mode_complexnumber.svg.png" class="inline" width="22px">
  - _Kompleksno število_ (ang. _Complex Number_)
  - Ustvari točko, ki predstavlja kompleksno število v kompleksni ravnini.
* - <img src="./geogebra/images/32px-Mode_roots.png" class="inline" width="22px">
  - _Ničle_ (ang. _Roots_)
  - Poišče ničle izbrane funkcije.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_line.svg.png" class="inline" width="22px"> Premice
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_line.svg.png" class="inline" width="22px">
  - _Premica_ (ang. _Line_)
  - Ustvari premico skozi dve izbrani točki.
* - <img src="./geogebra/images/32px-Mode_segment.svg.png" class="inline" width="22px">
  - _Daljica_ (ang. _Segment_)
  - Ustvari daljico med dvema izbranima točkama.
* - <img src="./geogebra/images/32px-Mode_ray.svg.png" class="inline" width="22px">
  - _Poltrak_ (ang. _Ray_)
  - Ustvari poltrak, ki se začne v prvi točki in gre skozi drugo točko.
* - <img src="./geogebra/images/32px-Mode_vector.svg.png" class="inline" width="22px">
  - _Vektor_ (ang. _Vector_)
  - Ustvari vektor od prve do druge izbrane točke.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_orthogonal.svg.png" class="inline" width="22px"> Posebne premice
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_orthogonal.svg.png" class="inline" width="22px">
  - _Pravokotnica_ (ang. _Perpendicular Line_)
  - Ustvari premico skozi izbrano točko, ki je pravokotna na izbrano premico.
* - <img src="./geogebra/images/32px-Mode_parallel.svg.png" class="inline" width="22px">
  - _Vzporednica_ (ang. _Parallel Line_)
  - Ustvari premico skozi izbrano točko, ki je vzporedna z izbrano premico.
* - <img src="./geogebra/images/32px-Mode_linebisector.svg.png" class="inline" width="22px">
  - _Simetrala daljice_ (ang. _Perpendicular Bisector_)
  - Ustvari simetralo daljice ali dveh izbranih točk.
* - <img src="./geogebra/images/32px-Mode_angularbisector.svg.png" class="inline" width="22px">
  - _Simetrala kota_ (ang. _Angle Bisector_)
  - Ustvari simetralo kota, ki ga določajo tri izbrane točke ali dve izbrani premici.
* - <img src="./geogebra/images/32px-Mode_tangent.svg.png" class="inline" width="22px">
  - _Tangente_ (ang. _Tangents_)
  - Ustvari tangente iz izbrane točke na krožnico (stožnico) ali tangento na graf funkcije v izbrani točki.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_polygon.svg.png" class="inline" width="22px"> Mnogokotniki
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_polygon.svg.png" class="inline" width="22px">
  - _Mnogokotnik_ (ang. _Polygon_)
  - Ustvari mnogokotnik z izbranimi oglišči. Konstrukcijo končamo s ponovnim klikom na prvo oglišče.
* - <img src="./geogebra/images/32px-Mode_regularpolygon.svg.png" class="inline" width="22px">
  - _Pravilni mnogokotnik_ (ang. _Regular Polygon_)
  - Ustvari pravilni mnogokotnik z danim številom oglišč nad daljico med dvema izbranima točkama.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_circle2.svg.png" class="inline" width="22px"> Krožnice in loki
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_circle2.svg.png" class="inline" width="22px">
  - _Krožnica s središčem skozi točko_ (ang. _Circle with Center through Point_)
  - Ustvari krožnico z izbranim središčem, ki gre skozi drugo izbrano točko.
* - <img src="./geogebra/images/32px-Mode_circlepointradius.svg.png" class="inline" width="22px">
  - _Krožnica s središčem in polmerom_ (ang. _Circle with Center and Radius_)
  - Ustvari krožnico z izbranim središčem in danim polmerom.
* - <img src="./geogebra/images/32px-Mode_compasses.svg.png" class="inline" width="22px">
  - _Šestilo_ (ang. _Compasses_)
  - Polmer krožnice določimo z dvema točkama ali daljico, nato izberemo središče.
* - <img src="./geogebra/images/32px-Mode_circle3.svg.png" class="inline" width="22px">
  - _Krožnica skozi tri točke_ (ang. _Circle through 3 Points_)
  - Ustvari krožnico, ki gre skozi tri izbrane točke.
* - <img src="./geogebra/images/32px-Mode_semicircle.svg.png" class="inline" width="22px">
  - _Polkrožnica_ (ang. _Semicircle through 2 Points_)
  - Ustvari polkrožnico nad daljico med dvema izbranima točkama.
* - <img src="./geogebra/images/32px-Mode_circlearc3.svg.png" class="inline" width="22px">
  - _Krožni lok_ (ang. _Circular Arc_)
  - Ustvari krožni lok z izbranim središčem, začetno točko in točko, ki določa konec loka.
* - <img src="./geogebra/images/32px-Mode_circumcirclearc3.svg.png" class="inline" width="22px">
  - _Lok skozi tri točke_ (ang. _Circumcircular Arc_)
  - Ustvari krožni lok skozi tri izbrane točke.
* - <img src="./geogebra/images/32px-Mode_circlesector3.svg.png" class="inline" width="22px">
  - _Krožni izsek_ (ang. _Circular Sector_)
  - Ustvari krožni izsek z izbranim središčem in dvema točkama, ki določata lok.
* - <img src="./geogebra/images/32px-Mode_circumcirclesector3.svg.png" class="inline" width="22px">
  - _Izsek skozi tri točke_ (ang. _Circumcircular Sector_)
  - Ustvari krožni izsek, katerega lok gre skozi tri izbrane točke.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_ellipse3.svg.png" class="inline" width="22px"> Stožnice
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_ellipse3.svg.png" class="inline" width="22px">
  - _Elipsa_ (ang. _Ellipse_)
  - Ustvari elipso z danima goriščema, ki gre skozi izbrano točko.
* - <img src="./geogebra/images/32px-Mode_hyperbola3.svg.png" class="inline" width="22px">
  - _Hiperbola_ (ang. _Hyperbola_)
  - Ustvari hiperbolo z danima goriščema, ki gre skozi izbrano točko.
* - <img src="./geogebra/images/32px-Mode_parabola.svg.png" class="inline" width="22px">
  - _Parabola_ (ang. _Parabola_)
  - Ustvari parabolo z danim goriščem (točko) in vodnico (premico).
* - <img src="./geogebra/images/32px-Mode_conic5.svg.png" class="inline" width="22px">
  - _Stožnica skozi pet točk_ (ang. _Conic through 5 Points_)
  - Ustvari stožnico, ki gre skozi pet izbranih točk.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_angle.svg.png" class="inline" width="22px"> Merjenje
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_angle.svg.png" class="inline" width="22px">
  - _Kot_ (ang. _Angle_)
  - Izmeri kot, ki ga določajo tri točke, dve premici (daljici) ali dva vektorja.
* - <img src="./geogebra/images/32px-Mode_anglefixed.svg.png" class="inline" width="22px">
  - _Kot z dano velikostjo_ (ang. _Angle with Given Size_)
  - Ustvari kot dane velikosti.
* - <img src="./geogebra/images/32px-Mode_distance.svg.png" class="inline" width="22px">
  - _Razdalja ali dolžina_ (ang. _Distance or Length_)
  - Izmeri razdaljo med dvema točkama ali dolžino daljice, obseg mnogokotnika ...
* - <img src="./geogebra/images/32px-Mode_area.svg.png" class="inline" width="22px">
  - _Ploščina_ (ang. _Area_)
  - Izmeri ploščino mnogokotnika, kroga ali elipse.
* - <img src="./geogebra/images/32px-Mode_slope.svg.png" class="inline" width="22px">
  - _Naklon_ (ang. _Slope_)
  - Izračuna smerni koeficient premice.
* - <img src="./geogebra/images/32px-Mode_createlist.svg.png" class="inline" width="22px">
  - _Seznam_ (ang. _List_)
  - Iz izbranih objektov ustvari seznam.
* - <img src="./geogebra/images/32px-Mode_relation.svg.png" class="inline" width="22px">
  - _Relacija_ (ang. _Relation_)
  - Prikaže odnos med dvema izbranima objektoma, npr. ali sta premici vzporedni oziroma ali točka leži na premici.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_mirroratline.svg.png" class="inline" width="22px"> Transformacije
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_mirroratline.svg.png" class="inline" width="22px">
  - _Zrcaljenje čez premico_ (ang. _Reflect about Line_)
  - Ustvari zrcalno sliko objekta glede na izbrano premico.
* - <img src="./geogebra/images/32px-Mode_mirroratpoint.svg.png" class="inline" width="22px">
  - _Zrcaljenje čez točko_ (ang. _Reflect about Point_)
  - Ustvari zrcalno sliko objekta glede na izbrano točko.
* - <img src="./geogebra/images/32px-Mode_mirroratcircle.svg.png" class="inline" width="22px">
  - _Zrcaljenje čez krožnico_ (ang. _Reflect about Circle_)
  - Ustvari sliko objekta pri inverziji glede na izbrano krožnico.
* - <img src="./geogebra/images/32px-Mode_rotatebyangle.svg.png" class="inline" width="22px">
  - _Vrtenje okoli točke_ (ang. _Rotate around Point_)
  - Zavrti objekt okoli izbrane točke za dani kot.
* - <img src="./geogebra/images/32px-Mode_translatebyvector.svg.png" class="inline" width="22px">
  - _Vzporedni premik za vektor_ (ang. _Translate by Vector_)
  - Premakne objekt za izbrani vektor.
* - <img src="./geogebra/images/32px-Mode_dilatefrompoint.svg.png" class="inline" width="22px">
  - _Središčni razteg_ (ang. _Dilate from Point_)
  - Raztegne (ali skrči) objekt glede na izbrano središče z danim faktorjem.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_slider.svg.png" class="inline" width="22px"> Posebni objekti
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_slider.svg.png" class="inline" width="22px">
  - _Drsnik_ (ang. _Slider_)
  - Ustvari drsnik, tj. število ali kot, ki ga lahko spreminjamo ročno ali z animacijo.
* - <img src="./geogebra/images/32px-Mode_text.svg.png" class="inline" width="22px">
  - _Besedilo_ (ang. _Text_)
  - Vstavi besedilo v konstrukcijo.
* - <img src="./geogebra/images/32px-Mode_buttonaction.svg.png" class="inline" width="22px">
  - _Gumb_ (ang. _Button_)
  - Ustvari gumb, ki ob kliku izvede ukaze (skripto).
* - <img src="./geogebra/images/32px-Mode_image.svg.png" class="inline" width="22px">
  - _Slika_ (ang. _Image_)
  - Vstavi sliko iz naprave ali s spletnega naslova.
* - <img src="./geogebra/images/32px-Mode_showcheckbox.svg.png" class="inline" width="22px">
  - _Potrditveno polje_ (ang. _Check Box_)
  - Ustvari potrditveno polje, s katerim prikažemo ali skrijemo izbrane objekte.
* - <img src="./geogebra/images/32px-Mode_textfieldaction.svg.png" class="inline" width="22px">
  - _Vnosno polje_ (ang. _Input Box_)
  - Ustvari polje, v katerega lahko vnašamo vrednosti.
:::
::::

::::{dropdown} <img src="./geogebra/images/32px-Mode_translateview.svg.png" class="inline" width="22px"> Splošna orodja
:::{list-table}
:header-rows: 1
* - Ikona
  - Orodje
  - Opis
* - <img src="./geogebra/images/32px-Mode_translateview.svg.png" class="inline" width="22px">
  - _Premik risalne površine_ (ang. _Move Graphics View_)
  - Premakne vidni del risalne površine.
* - <img src="./geogebra/images/32px-Mode_zoomin.svg.png" class="inline" width="22px">
  - _Povečaj_ (ang. _Zoom In_)
  - Približa pogled.
* - <img src="./geogebra/images/32px-Mode_zoomout.svg.png" class="inline" width="22px">
  - _Pomanjšaj_ (ang. _Zoom Out_)
  - Oddalji pogled.
* - <img src="./geogebra/images/32px-Mode_showhideobject.svg.png" class="inline" width="22px">
  - _Prikaži / skrij objekt_ (ang. _Show / Hide Object_)
  - Prikaže ali skrije izbrane objekte.
* - <img src="./geogebra/images/32px-Mode_showhidelabel.svg.png" class="inline" width="22px">
  - _Prikaži / skrij oznako_ (ang. _Show / Hide Label_)
  - Prikaže ali skrije oznake izbranih objektov.
* - <img src="./geogebra/images/32px-Mode_copyvisualstyle.svg.png" class="inline" width="22px">
  - _Kopiraj slog_ (ang. _Copy Visual Style_)
  - Kopira grafične lastnosti z enega objekta na drugega.
* - <img src="./geogebra/images/32px-Mode_delete.svg.png" class="inline" width="22px">
  - _Izbriši_ (ang. _Delete_)
  - Izbriše izbrani objekt.
:::
::::

Seveda je najlažji način za spoznavanje orodij, da jih sami preizkusite v GeoGebri!

::::{exercise}
:label: ex_GeogebraTools

1. Odprite GeoGebro in ustvarite novo datoteko (verjetno je to že narejeno privzeto).
2. Spremenite prikaz v <img src="./geogebra/images/32px-Perspectives_geometry.svg.png" class="inline" width="22px"> _Geometry_.
3. Z orodji <img src="./geogebra/images/32px-Mode_point.svg.png" class="inline" width="22px"> _Point_, <img src="./geogebra/images/32px-Mode_segment.svg.png" class="inline" width="22px"> _Segment_, <img src="./geogebra/images/32px-Mode_circle2.svg.png" class="inline" width="22px"> _Circle with Center through Point_ in <img src="./geogebra/images/32px-Mode_polygon.svg.png" class="inline" width="22px"> _Polygon_ ustvarite naslednje objekte:

:::{figure} ./geogebra/ex_GeogebraTools.png
:label: fig:ex_GeogebraTools
:alt: Daljica AB, krožnica s središčem C skozi točko D in pobarvan trikotnik z oglišči E, F in G.
:::
::::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

::::{solution} ex_GeogebraTools
:class: tip dropdown
1. Z orodjem <img src="./geogebra/images/32px-Mode_point.svg.png" class="inline" width="22px"> _Point_ ustvarite točki `A` in `B`.
2. Z orodjem <img src="./geogebra/images/32px-Mode_segment.svg.png" class="inline" width="22px"> _Segment_ ustvarite daljico `AB`.
3. Z orodjem <img src="./geogebra/images/32px-Mode_circle2.svg.png" class="inline" width="22px"> _Circle with Center through Point_ ustvarite krožnico s središčem v točki `C`, ki gre skozi točko `D`.
4. Z orodjem <img src="./geogebra/images/32px-Mode_polygon.svg.png" class="inline" width="22px"> _Polygon_ ustvarite trikotnik z oglišči `E`, `F` in `G`.

Vse korake si lahko ogledate spodaj:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/bmajgbvx/width/600/height/450/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="600px", height="450px", allowfullscreen=True)
:::
::::

## Vrstica za zamenjavo sloga

<img src="./geogebra/images/40px-Stylingbar_icon_graphics.svg.png" class="inline" width="22px"> _Vrstica za zamenjavo sloga_ (ang. _Style Bar_) omogoča hitro spreminjanje grafičnih lastnosti izbranih objektov, kot so barva, debelina črte, slog črte in polnilo.
Če vrstica ni vidna, jo odpremo z gumbom <img src="./geogebra/images/40px-Stylingbar_icon_graphics.svg.png" class="inline" width="22px"> v zgornjem desnem kotu pogleda.
Ko na risalni površini izberete objekt, vrstica za zamenjavo sloga ponuja različne možnosti za prilagajanje njegovega videza.
Možnosti so odvisne od vrste izbranega objekta. Če ni izbran noben objekt, vrstica za zamenjavo sloga prikaže možnosti sloga za pogled.

V vrstici za zamenjavo sloga so samo osnovne možnosti. Do naprednih možnosti pridete z gumbom <img src="./geogebra/images/32px-Settings.svg.png" class="inline" width="18px"> _Nastavitve_ (ang. _Settings_), ki odpre pogovorno okno z več možnostmi za prilagajanje sloga izbranega objekta. Če ni izbran noben objekt, gumb <img src="./geogebra/images/32px-Settings.svg.png" class="inline" width="18px"> _Nastavitve_ odpre pogovorno okno z možnostmi za prilagajanje sloga pogleda.

:::{exercise}
:label: ex_Stylebar
1. V datoteki, ki ste jo ustvarili v [Nalogi %s](#ex_GeogebraTools), izberite daljico `AB` in spremenite njeno barvo v rdečo, debelino črte na 4 in slog črte v črtkano.
2. Nato izberite točki `C` in `D` in jima spremenite slog in barvo, tako da bosta obe točki zeleni in v obliki križa <img src="./geogebra/images/16px-Stylingbar_point_cross.svg.png" class="inline" width="16px"> (to lahko naredite v enem koraku, če izberete obe točki hkrati).
3. Izberite trikotnik `EFG` in mu spremenite barvo polnila v modro s 50-odstotno prosojnostjo.
4. Z gumbom <img src="./geogebra/images/32px-Settings.svg.png" class="inline" width="18px"> _Nastavitve_ dodajte daljici `AB` _napis_ (ang. _Caption_) "Daljica AB", točki `C` pa napis "Središče krožnice".
5. Z orodjem <img src="./geogebra/images/32px-Mode_showhidelabel.svg.png" class="inline" width="18px"> _Prikaži / skrij oznako_ (ang. _Show / Hide Label_) prikažite napisa, ki ste ju dodali v prejšnjem koraku, vse druge oznake pa skrijte.
6. Z gumbom <img src="./geogebra/images/32px-Settings.svg.png" class="inline" width="18px"> _Nastavitve_ spremenite tudi slog pogleda, tako da bosta osi $x$ in $y$ prikazani s krepko zeleno črto.
7. Z orodjem <img src="./geogebra/images/32px-Mode_move.svg.png" class="inline" width="18px"> _Move_ premaknite objekte tako, da bo daljica čim bolj vodoravna, središče krožnice v točki `(0,0)` in vsa tri oglišča trikotnika v prvem kvadrantu.
:::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

::::{solution} ex_Stylebar
:class: tip dropdown
Na koncu naj bo vaša konstrukcija videti nekako takole:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/ajgm7nav/width/600/height/600/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/true/rc/false/ld/false/sdz/true/ctl/false", width="600px", height="600px", allowfullscreen=True)
:::
::::

## Ukazi

GeoGebra poleg orodij ponuja tudi _ukaze_ (ang. _commands_), ki jih vnašamo s tipkovnico. Skoraj vsako orodje ima ustrezen ukaz, zato lahko konstrukcije ustvarjamo tudi brez miške.

:::{note} Opomba
Obratno ne velja: ukazov je veliko več kot orodij.
Večina uporabnikov GeoGebre lahko brez težav dela z orodji, avtorji gradiv pa moramo znati uporabljati tudi ukaze. Tako lahko delamo hitreje in natančneje.
:::

:::{tip} Nasvet!
Dokumentacija ukazov je v angleščini, zato priporočamo, da tudi ukaze uporabljate v angleščini.
Več o ukazih in njihovi uporabi najdete v [dokumentaciji GeoGebre](https://geogebra.github.io/docs/manual/en/).
:::

Ukaz najhitreje vnesemo v _vrstico za vnos_ (ang. _Input Bar_), ki je običajno na dnu zaslona. Ukaze lahko vnašamo tudi v <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> _algebrsko okno_ (ang. _Algebra View_). Oboje vklopimo v meniju <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> _View_.

Najlažji način za spoznavanje ukazov je, da jih sami preizkusite v GeoGebri!

::::{exercise}
:label: ex_GeogebraUkazi-1

Sledite spodnjim korakom in v GeoGebri ustvarite trikotnik.

1. Odprite GeoGebro in ustvarite novo datoteko (verjetno je to že narejeno privzeto).
2. Izberite prikaz <img src="./geogebra/images/32px-Perspectives_geometry.svg.png" class="inline" width="22px"> _Geometry_.
3. V meniju <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> _View_ vklopite vrstico za vnos (_Input Bar_), če še ni vidna.

---

Namesto prvih treh korakov lahko konstrukcijo naredite kar tukaj:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/s57srg3g/width/500/height/500/border/888888/sfsb/true/smb/true/stb/true/stbh/false/ai/true/asb/false/sri/false/rc/true/ld/true/sdz/true/ctl/false/szb/true", width="500px", height="500px", allowfullscreen=True)
:::

4. V vrstico za vnos vnesite `(0,0)` in pritisnite {kbd}`Enter`. Nastane točka $A$; upoštevajte, da ji ime samodejno dodeli GeoGebra.
5. Vnesite `C=(4,0)` in pritisnite {kbd}`Enter`. Tako ustvarimo točko z izbranim imenom, v tem primeru $C$.
6. Vnesite `Cir` in opazujte, kako se prikaže seznam ukazov, ki se začnejo s `Cir`. S seznama izberite ukaz `Circle( <Point>, <Point> )` (uporabite lahko puščični tipki in {kbd}`Enter`). V vrstico za vnos se vpiše ukaz `Circle( <Point>, <Point> )`, prvi `<Point>` pa je označen.
7. Namesto prvega `<Point>` napišite `A` (pritisnite {kbd}`Tab` za samodejno dokončanje), namesto drugega pa `C`, tako da bo ukaz videti takole: `Circle( A, C )`. Pritisnite {kbd}`Enter` in nastane krožnica s središčem $A$, ki gre skozi točko $C$.
8. Vnesite ukaz `d=Circle(C,A)` in pritisnite {kbd}`Enter`. Nastane krožnica s središčem $C$, ki gre skozi točko $A$.
9. Opazujte, da je prva krožnica samodejno dobila ime `c`, drugo pa smo sami poimenovali `d`. V vrstici za zamenjavo sloga <img src="./geogebra/images/40px-Stylingbar_icon_graphics.svg.png" class="inline" width="22px"> vklopite oznaki krožnic, da vidite njuni imeni, in obe krožnici narišite črtkano.
10. Z ukazom `Intersect(c,d)` ustvarite presečišči krožnic `c` in `d`, točki $B$ in $D$.
11. Z ukazom `t=Polygon(A,C,B)` ustvarite trikotnik z oglišči $A$, $C$ in $B$.
12. Z ukazom `InteriorAngles(t)` prikažite notranje kote trikotnika $t$.
13. Z orodjem <img src="./geogebra/images/32px-Mode_distance.svg.png" class="inline" width="22px"> _Distance or Length_ izmerite dolžine stranic trikotnika. Za stranico $AB$ izberite orodje, kliknite na točko $A$ in nato na točko $B$; enako naredite še za stranici $AC$ in $BC$.
14. Z orodjem <img src="./geogebra/images/32px-Mode_move.svg.png" class="inline" width="22px"> _Move_ premaknite besedila z dolžinami stranic tako, da bo vse jasno vidno.

---

15. Dvakrat kliknite na besedilo, ki prikazuje dolžino $AC$. Odpre se okno za urejanje besedila, v katerem je nekaj podobnega kot `AC = distanceAC`. Kliknite na "Advanced" (napredno) in besedilo uredite tako, da bo `\operatorname{d}(A,C) = distanceAC`. Besedilo **uredite, ne izbrišite**: `distanceAC` je dinamični del besedila, ki prikazuje izmerjeno dolžino. Če se formula ne prikaže, vklopite "LaTeX formula" in izberite "Serif" (obe možnosti sta v zgornjem delu okna). V zavihku "Preview" (predogled) vidite, kako bo besedilo videti; biti mora nekaj podobnega kot $\operatorname{d}(A,C)=4$. Spremembe shranite s klikom na "OK".
16. Ponovite prejšnji korak za stranico $BC$, tako da bo besedilo prikazovalo $\operatorname{d}(B,C)=4$.

---

17. Ponovite 15. korak še za stranico $AB$. Upoštevajte, da tega besedila ne morete premakniti tako, da se ne bi prekrivalo s sliko. To popravite tako, da odprete nastavitve besedila (<img src="./geogebra/images/16px-Menu-options.svg.png" class="inline" width="22px"> _Settings_), v zavihku "Position" (položaj) pa vrednost v polju "Starting point" (začetna točka) spremenite iz `Midpoint(A,B)` v `Midpoint(A,B)+(-1,0)`. Zaprite okno in besedila po potrebi premaknite, da bo vse jasno vidno.

::::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

::::{solution} ex_GeogebraUkazi-1
:class: tip dropdown
Na koncu naj bo vaša konstrukcija videti nekako takole:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/qjmkhkwg/width/900/height/600/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/true/rc/false/ld/false/sdz/false/ctl/false", width="580px", height="600px", allowfullscreen=True)
:::
::::

:::{tip} Nasvet!
Ko v GeoGebri uporabljate ukaze, upoštevajte naslednje:

- Imena z veliko začetnico (npr. `A`, `B`, `C`) so namenjena točkam, imena z malo začetnico (npr. `a`, `b`, `c`) pa premicam, daljicam, krožnicam in vektorjem.
- Koordinate točke vnesemo v oklepajih in jih ločimo z vejico, npr. `(2,3)` za točko s koordinatama $x = 2$ in $y = 3$.
- Ukaz `v=(1,2)` zato ne ustvari točke, temveč vektor s komponentama 1 in 2.
- S tipko {kbd}`Tab` samodejno dokončate imena ukazov in objektov.
- S tipkama {kbd}`↑` in {kbd}`↓` se premikate po zgodovini ukazov v vrstici za vnos.
- Z gumbom <img src="./geogebra/images/24px-Menu-help.svg.png" class="inline" width="18px"> _Help_ (pomoč) desno od vrstice za vnos odprete dokumentacijo GeoGebre za ukaze.
:::

V [Nalogi %s](#ex_GeogebraUkazi-1) ste se naučili:

- ustvarjati geometrijske objekte z ukazi v vrstici za vnos,
- meriti kote in dolžine z ukazi in orodji,
- oblikovati besedilo s formulami LaTeX,
- z nastavitvijo "Starting point" določiti položaj besedila.

---

GeoGebra nam omogoča vizualizacijo osnovnih geometrijskih konstrukcij in iskanje vzorcev v njih.
Na primer, pri konstrukciji iz [Naloge %s](#ex_GeogebraUkazi-1) opazimo, da je trikotnik $ABC$ vedno enakostraničen, ne samo za izbiro točk $A=(0,0)$ in $C=(4,0)$, temveč za katero koli izbiro točk $A$ in $C$.
To vidimo, če točki $A$ in $C$ povlečemo z orodjem <img src="./geogebra/images/32px-Mode_move.svg.png" class="inline" width="18px"> _Move_: dolžine stranic $AB$, $BC$ in $CA$ so vedno enake.
Temu pravimo **test vlečenja** (ang. _dragging test_). Test vlečenja nam pomaga odkrivati geometrijske lastnosti in nam pogosto nakaže, kako jih dokazati. Sam pa ni dokaz: lastnost, ki jo opazimo, moramo še utemeljiti.

::::{exercise}
:label: ex_dokazTrikotnik
1. V konstrukciji iz [Naloge %s](#ex_GeogebraUkazi-1) z orodjem <img src="./geogebra/images/32px-Mode_move.svg.png" class="inline" width="18px"> _Move_ premikajte točki $A$ in $C$.
2. Opazujte dolžine stranic trikotnika in preverite, ali so vedno enake.
3. Na podlagi svojih opažanj zapišite kratek dokaz, da je trikotnik $ABC$ vedno enakostraničen.

Poskusite lahko kar s konstrukcijo tukaj:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/qjmkhkwg/width/900/height/600/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/true/rc/false/ld/false/sdz/false/ctl/true", width="560px", height="400px", allowfullscreen=True)
:::

::::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

:::{solution} ex_dokazTrikotnik
:class: tip dropdown

**Dokaz.** Točki $B$ in $C$ ležita na krožnici `c` s središčem $A$, zato je $|AB| = |AC|$.
Točki $A$ in $B$ ležita na krožnici `d` s središčem $C$, zato je $|CB| = |CA|$.
Torej so vse tri stranice enako dolge, $|AB| = |AC| = |BC|$, in trikotnik $ABC$ je enakostraničen.
:::

V prejšnji nalogi smo s testom vlečenja odkrili, da je trikotnik $ABC$ vedno enakostraničen, nato pa smo to tudi dokazali.
S testom vlečenja lahko vidimo tudi, da so vsi koti enakostraničnega trikotnika enaki in merijo $60^\circ$. To sledi iz dejstva, da so v enakostraničnem trikotniku vsi trije koti enaki, vsota notranjih kotov v trikotniku pa je vedno $180^\circ$.

:::{exercise}
:label: ex_TrikotnikKot
Ustvarite novo konstrukcijo v GeoGebri, ki pokaže, da je vsota notranjih kotov v trikotniku vedno $180^\circ$.
:::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

::::{solution} ex_TrikotnikKot
:class: tip dropdown
1. Z orodjem <img src="./geogebra/images/32px-Mode_point.svg.png" class="inline" width="22px"> _Point_ ustvarite tri točke `A`, `B` in `C`.
2. Z ukazi `c=Segment(A,B)`, `a=Segment(B,C)` in `b=Segment(C,A)` ustvarite stranice trikotnika (lahko tudi z orodjem <img src="./geogebra/images/32px-Mode_segment.svg.png" class="inline" width="22px"> _Segment_, vendar bodo imena stranic potem drugačna).
3. Z ukazom `Angle(B,A,C)` prikažite kot pri oglišču `A`, z ukazom `Angle(A,B,C)` kot pri oglišču `B` in z ukazom `Angle(A,C,B)` kot pri oglišču `C`.
4. Z ukazom `Line(C,c)` ustvarite premico, ki gre skozi točko `C` in je vzporedna s stranico `c` (tj. z daljico $AB$).
5. Podobno z ukazoma `Line(A,a)` in `Line(B,b)` ustvarite premico skozi točko `A`, vzporedno s stranico $BC$, in premico skozi točko `B`, vzporedno s stranico $CA$.
6. Z orodjem <img src="./geogebra/images/32px-Mode_intersect.svg.png" class="inline" width="22px"> _Intersect_ ustvarite presečišča vseh parov teh premic.
7. Z ukazom `Angle` prikažite kote, ki jih te premice oklepajo s stranicami trikotnika. Pri tem uporabite točke, ki ste jih ustvarili v prejšnjem koraku.
8. V vrstici za zamenjavo sloga kotom prilagodite slog, tako da bodo enaki koti enake barve.

Na koncu naj bo vaša konstrukcija videti nekako takole:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/kj3d2jem/width/580/height/400/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/true/rc/true/ld/false/sdz/true/ctl/false", width="560px", height="600px", allowfullscreen=True)
:::

::::

## Algebrsko okno, prosti in odvisni objekti ter potrditveno polje

Kot smo že omenili, lahko ukaze vnašamo tudi v <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> _algebrsko okno_ (ang. _Algebra View_).
To okno pa ima še eno vlogo: v njem je seznam vseh objektov konstrukcije z njihovimi definicijami in vrednostmi.

:::{exercise}
:label: ex_pentagram
1. V GeoGebri ustvarite novo konstrukcijo.
2. V meniju <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> _View_ vklopite <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> _Algebra_ (algebrsko okno), če še ni vklopljeno.
3. Z orodjem <img src="./geogebra/images/32px-Mode_point.svg.png" class="inline" width="22px"> _Point_ ustvarite točki $A$ in $B$.
4. V vrstico za vnos vnesite ukaz `p=Polygon(A,B,5)` in pritisnite {kbd}`Enter`. Nastane pravilni petkotnik `p` z oglišči $A$, $B$, $C$, $D$ in $E$; točke $C$, $D$ in $E$ ustvari in poimenuje GeoGebra.
5. Narišite vse diagonale petkotnika. V vrstico za vnos zaporedoma vnesite ukaze:
   - `d1=Segment(A,C)`
   - `d2=Segment(C,E)`
   - `d3=Segment(E,B)`
   - `d4=Segment(B,D)`
   - `d5=Segment(D,A)`
6. Z orodji ali ukazi poiščite presečišča diagonal in jih poimenujte $P$, $Q$, $R$, $S$ in $T$.
7. Z ukazom `Polygon` ustvarite zvezdo, katere oglišča so točke $P$, $Q$, $R$, $S$, $T$ in oglišča petkotnika.
8. Skrijte petkotnik, njegove stranice in diagonale. Uporabite orodje <img src="./geogebra/images/32px-Mode_showhideobject.svg.png" class="inline" width="22px"> _Show/Hide Object_ ali kliknite krogec levo od objekta v algebrskem oknu. Stranice petkotnika so samostojni objekti, ki jih algebrsko okno privzeto ne prikazuje, zato jih skrijte z orodjem _Show/Hide Object_.
:::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

::::{solution} ex_pentagram
:class: tip dropdown
Presečišča poiščete z ukazom `Intersect`, npr. `P=Intersect(d1,d3)`.
Če presečišča poimenujete kot v naši konstrukciji ($P$ za $d_1$ in $d_3$, $Q$ za $d_1$ in $d_4$, $R$ za $d_2$ in $d_4$, $S$ za $d_2$ in $d_5$ ter $T$ za $d_3$ in $d_5$), zvezdo ustvarite z ukazom `Polygon(A,P,B,Q,C,R,D,S,E,T)`.

Na koncu naj bo vaša konstrukcija videti nekako takole:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/keuambxs/width/1271/height/679/border/888888/sfsb/true/smb/true/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/false/ctl/false", width="560px", height="600px", allowfullscreen=True)
:::

::::

Točki $A$ in $B$ sta **prosti točki** (ang. _free points_): nista odvisni od nobenega drugega objekta, zato ju lahko poljubno premikamo po risalni površini.
Vse druge točke v konstrukciji so **odvisne točke** (ang. _dependent points_): določajo jih drugi objekti, zato se premaknejo, ko se premaknejo ti objekti.
Enako ločimo tudi druge objekte: petkotnik `p` in diagonale so odvisni objekti, saj smo jih ustvarili iz točk $A$ in $B$.

Proste točke so privzeto modre, odvisne pa sive.
Točke na objektu (npr. točka na krožnici) so svetlo modre: premikamo jih lahko, vendar le po tem objektu.
Barvo točke lahko spremenimo v vrstici za zamenjavo sloga ali v nastavitvah objekta, zato barva ni zanesljiv znak vrste točke.
Zanesljivejše je algebrsko okno: če v njegovi vrstici za zamenjavo sloga izberemo "Sort by" (razvrsti po) in nato "Dependency" (odvisnost), se objekti razvrstijo v skupini prostih in odvisnih objektov.

---

Objekte lahko skrijemo ali prikažemo z orodjem <img src="./geogebra/images/32px-Mode_showhideobject.svg.png" class="inline" width="22px"> _Show/Hide Object_ ali s klikom na krogec levo od objekta v algebrskem oknu.
Če želimo, da to izbiro naredi uporabnik naše konstrukcije, uporabimo **potrditveno polje** (ang. _check box_).
Ustvarimo ga z orodjem <img src="./geogebra/images/32px-Mode_showcheckbox.svg.png" class="inline" width="22px"> _Check Box_ ali z ukazom `Checkbox`.
Na risalni površini se prikaže kot okvirček z napisom, v algebrskem oknu pa kot logična vrednost (ang. _boolean_), ki je `true`, ko je polje odkljukano, in `false`, ko ni.
To vrednost lahko uporabimo kot pogoj za prikaz drugih objektov v konstrukciji.

:::{exercise}
:label: ex_checkbox
1. V konstrukciji iz [Naloge %s](#ex_pentagram) ustvarite potrditveno polje z napisom "Prikaži petkotnik in diagonale".
2. S tem poljem prikazujte in skrivajte petkotnik, njegove stranice in diagonale.
:::

:::{margin}
[Seznam nalog](#07_geogebraUvod_vaje)
:::

::::{solution} ex_checkbox
:class: tip dropdown
1. V vrstico za vnos vnesite ukaz `cb=Checkbox("Prikaži petkotnik in diagonale", {p})`. Nastane potrditveno polje `cb`.
2. Drugi argument ukaza `Checkbox` je seznam objektov, ki so vidni le, ko je polje odkljukano. V našem seznamu je samo petkotnik `p`, zato polje ne nadzoruje njegovih stranic (v naši konstrukciji so to `f`, `g`, `h`, `i` in `j`) in diagonal.
3. Stranice in diagonale vključite tako, da za vsako odprete <img src="./geogebra/images/16px-Menu-options.svg.png" class="inline" width="22px"> _Settings_ in izberete zavihek "Advanced" (napredno). V polje "Condition to Show Object" (pogoj za prikaz objekta) vpišite `cb` (ime potrditvenega polja) in zaprite okno.

Hitreje gre, če vse objekte naštejete že v ukazu: `cb=Checkbox("Prikaži petkotnik in diagonale", {p, f, g, h, i, j, d1, d2, d3, d4, d5})`.

Na koncu naj bo vaša konstrukcija videti nekako takole:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/rwcmkgfe/width/600/height/582/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="570px", height="600px", allowfullscreen=True)
:::

::::

## Izvoz konstrukcije kot slike

Konstrukcije lahko iz GeoGebre izvozimo kot slike v različnih formatih, npr. PNG, SVG ali PDF:

1. V meniju <img src="./geogebra/images/16px-Menu-file.svg.png" class="inline" width="22px"> _File_ izberite <img src="./geogebra/images/24px-Menu-download.svg.png" class="inline" width="22px"> _Download as..._.
2. Izberite želeni format slike (npr. `.png`, `.svg` ali `.pdf`).

Sliko nato vstavimo v dokument LaTeX z ukazom `\includegraphics` (glejte razdelek [](#latexOsnovnaOkolja_slike)).
Za dokumente LaTeX je najprimernejši format PDF, ker je vektorski: slika ostane ostra pri vsaki povečavi.

Poseben format je _PGF/TikZ_: GeoGebra konstrukcijo izvozi kot kodo TikZ, ki jo lahko vstavimo neposredno v dokument LaTeX.

(07_geogebraUvod_vaje)=
## Naloge

Tukaj so naloge sedmega poglavja:

- [ ] [Naloga %s](#ex_GeogebraAccount): Ustvarjanje računa GeoGebra.
- [ ] [Naloga %s](#ex_GeogebraTools): Spoznavanje orodij GeoGebre.
- [ ] [Naloga %s](#ex_Stylebar): Uporaba vrstice za zamenjavo sloga.
- [ ] [Naloga %s](#ex_GeogebraUkazi-1): Spoznavanje ukazov GeoGebre.
- [ ] [Naloga %s](#ex_dokazTrikotnik): Test vlečenja in dokaz, da je trikotnik enakostraničen.
- [ ] [Naloga %s](#ex_TrikotnikKot): Vsota notranjih kotov v trikotniku.
- [ ] [Naloga %s](#ex_pentagram): Pravilni petkotnik in zvezda.
- [ ] [Naloga %s](#ex_checkbox): Prikaz objektov s potrditvenim poljem.
- [ ] [Naloga %s](#ex_anglesCircle): Središčni in obodni kot.
- [ ] [Naloga %s](#ex_TriangleCenters): Višinska točka, težišče in središče očrtane krožnice.
- [ ] [Naloga %s](#ex_midPointsCuadrilateral): Razpolovišča stranic štirikotnika.

::::{exercise}
:label: ex_anglesCircle
V GeoGebri ustvarite konstrukcijo, prikazano na [Sliki %s](#fig:angles_circle): točka $A$ je središče krožnice, točke $B$, $C$ in $D$ pa ležijo na krožnici.
S testom vlečenja ugotovite, kakšna je povezava med kotoma $\alpha$ in $\beta$, nato jo dokažite.
Pri vlečenju premaknite točko $B$ tudi na lok med točkama $C$ in $D$.

:::{figure} ./geogebra/ex_anglesCircle.png
:label: fig:angles_circle
:align: center
:width: 500px
:alt: Krožnica s središčem A in točkami B, C in D na krožnici. Kot alfa je kot CAD pri središču A, kot beta pa kot CBD pri točki B.

Kota $\alpha$ in $\beta$ v krožnici.
:::

::::

:::{exercise}
:label: ex_TriangleCenters
V GeoGebri ustvarite konstrukcijo, ki prikazuje višinsko točko (ortocenter), težišče in središče trikotniku očrtane krožnice.
Kaj opazite, ko premikate oglišča trikotnika?
:::

:::{exercise}
:label: ex_midPointsCuadrilateral
V GeoGebri ustvarite konstrukcijo z naslednjimi elementi:
1. štirikotnik $\square ABCD$,
2. razpolovišča $E$, $F$, $G$ in $H$ njegovih stranic,
3. štirikotnik $\square EFGH$.

Ne glede na to, kje so točke $A$, $B$, $C$ in $D$, ima štirikotnik $\square EFGH$ vedno posebno lastnost. S testom vlečenja ugotovite, katero, nato jo dokažite.
:::
