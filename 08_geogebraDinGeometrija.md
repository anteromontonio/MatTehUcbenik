---
kernelspec:
  name: python
  display_name: Python 3
---

(08_geogebraDinGeometrija)=
# Dinamična geometrija z GeoGebro

:::{code-cell} python
:tags: remove-input
import IPython.display as display
from IPython.display import IFrame
:::

V poglavju [](./07_geogebraUvod.md) smo spoznali osnove dela z GeoGebro. V tem poglavju bomo raziskali, kako z GeoGebro ustvarimo dinamične konstrukcije in animacije.

:::{admonition} Cilji poglavja
:class: tip
Po tem poglavju boste znali:

- ustvariti točko na objektu in jo animirati,
- ustvariti drsnike in jim nastaviti lastnosti (najmanjšo in največjo vrednost, prirastek, hitrost animacije),
- objektom določiti dinamične barve s pogojnim ukazom `If()`,
- z ukazom `Sequence()` ustvariti zaporedja objektov,
- z ukazoma `Element()` in `Execute()` iz zaporedja ustvariti samostojne objekte.

Predvideni čas: 3 do 4 pedagoške ure.
:::

## Točka na objektu

Dinamično konstrukcijo najlažje ustvarimo s točko, ki je vezana na drug objekt. Točko lahko postavimo na premico, krožnico ali katerikoli drug objekt; tako jo lahko premikamo, vendar samo po tem objektu.

:::{exercise}
:label: ex-paralelogram

1. Ustvarite točki $A$ in $B$ ter premico $f$ skozi ti dve točki.
2. Ustvarite premico $g$, ki je vzporedna premici $f$. Uporabite lahko orodje <img src="./geogebra/images/32px-Mode_parallel.svg.png" class="inline" width="22px"> *Parallel Line* (*Vzporednica*) in pomožno točko $P$, ki jo nato skrijete, oziroma ukaz `g=Line(P, f)`.
3. Ustvarite točko $C$ na premici $g$. Uporabite orodje <img src="./geogebra/images/32px-Mode_pointonobject.svg.png" class="inline" width="22px"> *Point on Object* (*Točka na objektu*) oziroma ukaz `C=Point(g)`.
4. Ustvarite vektor $v=\overrightarrow{AB}$. Uporabite lahko orodje <img src="./geogebra/images/32px-Mode_vector.svg.png" class="inline" width="22px"> *Vector* (*Vektor*) oziroma ukaz `v=Vector(A, B)` ali ukaz `v=B-A`. Opazite razliko med ukazoma: prvi ustvari vektor, ki se začne v točki $A$ in konča v točki $B$, drugi pa enak vektor z začetkom v koordinatnem izhodišču. V tej nalogi razlika ni pomembna, saj bomo vektor uporabili le za premik točke.
5. Z orodjem <img src="./geogebra/images/32px-Mode_translatebyvector.svg.png" class="inline" width="22px"> *Translate by Vector* (*Vzporedni premik za vektor*) oziroma ukazom `D=Translate(C, v)` ustvarite točko $D$, ki je slika točke $C$ pri vzporednem premiku za vektor $v$.
6. Z orodjem <img src="./geogebra/images/32px-Mode_polygon.svg.png" class="inline" width="22px"> *Polygon* (*Mnogokotnik*) oziroma ukazom `Polygon(A, B, D, C)` ustvarite štirikotnik $ABDC$.
7. V vrstici za zamenjavo sloga z gumbom <img src="./geogebra/images/32px-Mode_showhidelabel.svg.png" class="inline" width="22px"> za oznake (ang. *Set label style*) prikažite ploščino štirikotnika: izberite možnost "Value" (vrednost).
8. Poiščite točko $C$ v algebrskem oknu. Opazite, da ima gumb <img src="./geogebra/images/18px-Nav_play_circle.svg.png" class="inline" width="16px"> *Play* (predvajaj); kliknite ga in opazujte, kako se spreminja ploščina štirikotnika $ABDC$. Kaj opazite? Ali lahko to dokažete?
:::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

::::{solution} ex-paralelogram
:class: tip dropdown
Spodaj lahko vidite rešitev v GeoGebri.

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/jsje5fbj/width/800/height/571/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="570", height=413, allowfullscreen=True)
:::

Odprete jo lahko tudi [v GeoGebri](https://www.geogebra.org/classic/jsje5fbj).
::::

Točko na objektu (npr. na premici, krožnici, grafu funkcije ali robu mnogokotnika) lahko animiramo. To naredimo tako, da v algebrskem oknu kliknemo na gumb <img src="./geogebra/images/18px-Nav_play_circle.svg.png" class="inline" width="16px"> *Play* poleg točke ali uporabimo ukaz `StartAnimation(<točka>)`. Točka se nato začne premikati po objektu, na katerem leži.

Animiramo pa lahko samo točke na objektih. Točke v notranjosti območja, ki jo ustvarimo npr. z ukazom `PointIn(<mnogokotnik>)`, GeoGebra ne zna animirati. Položaj točke na objektu lahko nadziramo tudi z drsnikom: ukaz `Point(<objekt>, <parameter>)` postavi točko na objekt glede na vrednost parametra, za parameter pa uporabimo drsnik.

## Drsniki

Drsniki so pravzaprav le orodja za spreminjanje vrednosti spremenljivk. Vendar pa so zelo uporabni pri ustvarjanju dinamičnih konstrukcij, saj lahko z njimi spreminjamo vrednosti in opazujemo, kako se konstrukcija spreminja.

Drsniki imajo tri glavne lastnosti: `Min` (najmanjša vrednost), `Max` (največja vrednost) in `Increment` (prirastek). `Min` in `Max` določata obseg vrednosti, ki jih drsnik lahko zavzame, `Increment` pa, za koliko se vrednost spremeni v enem koraku, ko premikamo drsnik.

Drsnik ustvarimo z orodjem <img src="./geogebra/images/32px-Mode_slider.svg.png" class="inline" width="22px"> *Slider* (*Drsnik*), ki odpre okno za nastavitev lastnosti drsnika. Drsnik lahko ustvarimo tudi tako, da v vrstico za vnos vnesemo ime in vrednost spremenljivke, na primer `a=5`, kar ustvari spremenljivko z imenom `a` in začetno vrednostjo $5$. Nato kliknemo na tri pike poleg imena spremenljivke v algebrskem oknu in izberemo *Create slider* (*Ustvari drsnik*). Tako dobimo drsnik s privzetimi lastnostmi (`Min=-5`, `Max=5`, `Increment=0.1`), ki jih lahko spremenimo z dvojnim klikom na drsnik na risalni površini ali z desnim klikom na ime spremenljivke v algebrskem oknu in izbiro *Settings* (*Nastavitve*). V oknu z nastavitvami lahko spremenimo lastnosti `Min`, `Max` in `Increment`, pa tudi druge lastnosti, kot so barva, slog in vidnost.

:::{exercise}
:label: ex-drsniki-1
1. V GeoGebri ustvarite novo datoteko in izberite prikaz <img src="./geogebra/images/32px-Perspectives_geometry.svg.png" class="inline" width="22px"> *Geometry*. V meniju <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> *View* vklopite <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> *Algebra* (algebrsko okno), če še ni vklopljeno.
2. V vrstici za zamenjavo sloga z gumbom <img src="./geogebra/images/20px-Stylingbar_graphicsview_show_or_hide_the_axes.svg.png" class="inline" width="22px"> skrijte osi na risalni površini.
3. Z orodjem <img src="./geogebra/images/32px-Mode_slider.svg.png" class="inline" width="22px"> *Slider* (*Drsnik*) ali z vnosom `k=1` in `b=1` v vrstico za vnos ustvarite drsnika `k` in `b`. Drsnikoma nastavite naslednje lastnosti:
   - Drsnik `k`: `Min=-20`, `Max=20`, `Increment=0.5`
   - Drsnik `b`: `Min=-5`, `Max=5`, `Increment=0.1`
4. V vrstico za vnos vnesite premico z enačbo `y=k*x+b`.
5. Z orodjem <img src="./geogebra/images/32px-Mode_slope.svg.png" class="inline" width="22px"> *Slope* (*Naklon*) oziroma ukazom `Slope(<premica>)` izračunajte naklon premice in ga prikažite na risalni površini.
6. Z ukazom `Segment((0, 0), Intersect(<premica>, yAxis))` ustvarite daljico med koordinatnim izhodiščem in presečiščem premice z osjo $y$.
7. Daljico in drsnik $b$ pobarvajte z isto barvo, drsnik $k$ in naklon pa z drugo barvo.
8. GeoGebra je naklon poimenovala samodejno (npr. $a$), zato se njegovo ime ne ujema z imenom drsnika $k$. V nastavitvah mu dodajte napis (ang. *Caption*) `k`, ki se ujema z imenom drsnika. Za oznako izberite možnost "Caption & Value" (napis in vrednost), da se prikaže tudi vrednost naklona.
9. Ponovite 8. korak za daljico, ki naj dobi napis `b`.
10. Premikajte drsnika in opazujte, kako se spreminjajo premica, njen naklon in presečišče z osjo $y$.
:::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

::::{solution} ex-drsniki-1
:class: tip dropdown
Spodaj lahko vidite rešitev v GeoGebri.

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/a8bv9bss/width/1140/height/690/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="570", height=345, allowfullscreen=True)
:::

Odprete jo lahko tudi [v GeoGebri](https://www.geogebra.org/classic/a8bv9bss).
::::

:::{exercise} Trikotniška neenakost
:label: ex-drsniki-2

Klasični rezultat v geometriji pravi, da trikotnik s stranicami dolžin $a$, $b$ in $c$ obstaja natanko tedaj, ko veljajo neenakosti:

\begin{align*}
a + b &> c \\
a + c &> b \\
b + c &> a
\end{align*}

Te neenakosti imenujemo *trikotniške neenakosti*. V tej nalogi bomo z drsniki za dolžine stranic ustvarili dinamično konstrukcijo, ki bo prikazala, kdaj lahko sestavimo trikotnik.

1. V GeoGebri ustvarite novo datoteko in izberite prikaz <img src="./geogebra/images/32px-Perspectives_geometry.svg.png" class="inline" width="22px"> *Geometry*. V meniju <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> *View* vklopite <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> *Algebra* (algebrsko okno), če še ni vklopljeno.
2. Z orodjem <img src="./geogebra/images/32px-Mode_slider.svg.png" class="inline" width="22px"> *Slider* (*Drsnik*) ali z vnosom `a=5`, `b=5` in `c=5` v vrstico za vnos ustvarite tri drsnike `a`, `b` in `c`. Drsnikom nastavite naslednje lastnosti:
   - Drsnik `a`: `Min=1`, `Max=10`, `Increment=0.1`
   - Drsnik `b`: `Min=1`, `Max=10`, `Increment=0.1`
   - Drsnik `c`: `Min=1`, `Max=10`, `Increment=0.1`
3. Ustvarite točko $A$, nato pa z orodjem <img src="./geogebra/images/32px-Mode_segmentfixed.svg.png" class="inline" width="22px"> *Segment with Given Length* (*Daljica z dano dolžino*) oziroma ukazom `Segment(A, c)` ustvarite daljico $AB$ dolžine $c$.
4. Z orodjem <img src="./geogebra/images/32px-Mode_circlepointradius.svg.png" class="inline" width="22px"> *Circle with Center and Radius* (*Krožnica s središčem in polmerom*) oziroma ukazom `Circle(A, b)` ustvarite krožnico s središčem v točki $A$ in polmerom $b$.
5. Z orodjem <img src="./geogebra/images/32px-Mode_circlepointradius.svg.png" class="inline" width="22px"> *Circle with Center and Radius* (*Krožnica s središčem in polmerom*) oziroma ukazom `Circle(B, a)` ustvarite krožnico s središčem v točki $B$ in polmerom $a$.
6. Z orodjem <img src="./geogebra/images/32px-Mode_intersect.svg.png" class="inline" width="22px"> *Intersect* (*Presečišče*) oziroma ukazom `Intersect(<krožnica1>, <krožnica2>)` ustvarite točko $C$ kot presečišče obeh krožnic. GeoGebra ustvari obe presečišči; drugo lahko skrijete.
7. Z orodjem <img src="./geogebra/images/32px-Mode_polygon.svg.png" class="inline" width="22px"> *Polygon* (*Mnogokotnik*) oziroma ukazom `Polygon(A, B, C)` ustvarite trikotnik $ABC$.

---

GeoGebra omogoča tudi dinamične barve. Barvo lahko določimo s pogojnim ukazom `If()`, ki preveri pogoj in vrne eno vrednost, če pogoj velja, in drugo vrednost, če ne velja. V našem primeru bomo z ukazom `If()` določili barve drsnikov glede na to, ali velja ustrezna trikotniška neenakost.

8. Izberite dve barvi, ki bosta prikazovali, ali neenakost velja, na primer zeleno, če velja, in rdečo, če ne velja. Potrebujete RGB kodi obeh barv; poiščete ju lahko s spletnim orodjem, kot je [HTML Color Picker](https://www.w3schools.com/colors/colors_picker.asp). V našem primeru bomo uporabili zeleno z RGB kodo `(0, 153, 51)` in rdečo z RGB kodo `(204, 0, 0)`.
9. Barvo drsnika `a` nastavite z ukazom `If()`:
   - Z desnim klikom na drsnik `a` v algebrskem oknu odprite *Settings* (*Nastavitve*).
   - Izberite zavihek "Advanced" (napredno).
   - V razdelku "Dynamic Colours" (dinamične barve) v polje "Red" (rdeča) vnesite izraz `If(a < b + c, 0, 204/255)`. Ta izraz določa rdečo komponento barve glede na to, ali velja neenakost `a < b + c`: če velja, je rdeča komponenta $0$ (rdeča komponenta izbrane zelene barve), če ne velja, pa $204/255$ (rdeča komponenta izbrane rdeče barve). Vrednost mora biti med $0$ in $1$, zato delimo z $255$.
   - V polje "Green" (zelena) vnesite izraz `If(a < b + c, 153/255, 0)`.
   - V polje "Blue" (modra) vnesite izraz `If(a < b + c, 51/255, 0)`.
10. Ponovite 9. korak za drsnika `b` in `c`, pri čemer pogoj v ukazu `If()` prilagodite ustrezni neenakosti:
    - Za drsnik `b`: `If(b < a + c, ...)`
    - Za drsnik `c`: `If(c < a + b, ...)`
11. Premikajte drsnike in opazujte, kako se spreminjajo njihove barve. Ko so izpolnjene vse trikotniške neenakosti, so vsi drsniki zeleni, kar pomeni, da lahko z danimi dolžinami stranic sestavimo trikotnik. Če katera od neenakosti ni izpolnjena, je ustrezni drsnik rdeč, kar pomeni, da trikotnika ni mogoče sestaviti.
:::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

::::{solution} ex-drsniki-2
:class: tip dropdown

Spodaj lahko vidite rešitev v GeoGebri.

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/ajje5wsn/width/1140/height/500/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/false/ctl/false", width="570", height="250px", allowfullscreen=True)
:::

Odprete jo lahko tudi [v GeoGebri](https://www.geogebra.org/classic/ajje5wsn).
::::

Drsnike lahko uporabimo tudi za animacije. Animacijo začnemo s klikom na gumb <img src="./geogebra/images/18px-Nav_play_circle.svg.png" class="inline" width="16px"> *Play* poleg drsnika v algebrskem oknu ali z ukazom `StartAnimation(<drsnik>)`. Vrednost drsnika se nato samodejno spreminja za izbrani prirastek, kar nam omogoča ustvarjanje animacij v konstrukciji.

:::{exercise}
:label: ex-drsniki-3
1. V GeoGebri ustvarite novo datoteko in izberite prikaz <img src="./geogebra/images/32px-Perspectives_geometry.svg.png" class="inline" width="22px"> *Geometry*. V meniju <img src="./geogebra/images/16px-Menu-view.svg.png" class="inline" width="22px"> *View* vklopite <img src="./geogebra/images/16px-Menu_view_algebra.svg.png" class="inline" width="22px"> *Algebra* (algebrsko okno), če še ni vklopljeno.
2. Ustvarite drsnik $t$: vnesite `t=1`, nato kliknite na tri pike poleg imena spremenljivke v algebrskem oknu in izberite *Create slider* (*Ustvari drsnik*). Drsniku nastavite naslednje lastnosti: `Min=0`, `Max=1`, `Increment=0.01`.
3. Na enak način ustvarite drsnik $\alpha$ z lastnostmi `Min=0`, `Max=2 pi`, `Increment=0.01`. Črko $\alpha$ vnesete z bližnjico {kbd}`Alt`+{kbd}`A`, število $\pi$ pa tako, da napišete `pi` ali uporabite bližnjico {kbd}`Alt`+{kbd}`P`. Obe lahko vnesete tudi z zaslonsko tipkovnico GeoGebre.
4. Z ukazom `A=Rotate((1,0), α)` ustvarite točko $A$, ki jo dobimo z vrtenjem točke $(1,0)$ okoli koordinatnega izhodišča za kot $\alpha$.
5. Ustvarite točko $B$ s koordinatama $(0,2)$.
6. Z ukazom `C=Translate(B, t*(1,1))` ustvarite točko $C$, ki je slika točke $B$ pri vzporednem premiku za vektor $t\cdot(1,1)$.
7. V algebrskem oknu kliknite na gumb <img src="./geogebra/images/18px-Nav_play_circle.svg.png" class="inline" width="16px"> *Play* poleg drsnika $t$, da začnete animacijo.
8. Ponovite 7. korak za drsnik $\alpha$.
9. V nastavitvah drsnikov spremenite lastnosti "Speed" (hitrost) in "Repeat" (ponavljanje) ter tako prilagodite hitrost in način ponavljanja animacije.
:::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

::::{solution} ex-drsniki-3
:class: tip dropdown

Spodaj lahko vidite rešitev v GeoGebri.

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/z9cvwq23/width/1140/height/591/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/false/ctl/false", width="570", height="295px", allowfullscreen=True)
:::

Odprete jo lahko tudi [v GeoGebri](https://www.geogebra.org/classic/z9cvwq23).
::::

::::{exercise}
:label: ex-drsniki-4
V GeoGebri ustvarite konstrukcijo, ki prikazuje seštevanje dveh celih števil med $-10$ in $10$.
Za vsako število uporabite drsnik, rezultat seštevanja pa prikažite dinamično.
Navdih lahko poiščete v naslednji konstrukciji:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/jganuymt/width/1140/height/591/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="570", height="296px", allowfullscreen=True)
:::

::::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

:::{solution} ex-drsniki-4
:class: tip dropdown
Zgornja konstrukcija je ena od možnih rešitev.
Odprete jo lahko [v GeoGebri](https://www.geogebra.org/classic/jganuymt).

Koraki za ustvarjanje te konstrukcije so naslednji:
1. Ustvarite drsnika `a` in `b` z lastnostmi `Min=-10`, `Max=10`, `Increment=1`.
2. Ustvarite pomožni točki $X=(0,1)$ in $Y=(a,2)$ z ukazoma `X=(0,1)` in `Y=(a,2)`.
3. Ustvarite točki $A=(a,1)$ in $B=(a+b,2)$ z ukazoma `A=(a,1)` in `B=(a+b,2)`.
4. Ustvarite vektorja `v1=Vector(X,A)` in `v2=Vector(Y,B)`.
5. Z ukazom `C=(a+b,0)` ustvarite točko $C$, ki prikazuje rezultat seštevanja.
6. Dodajte oznake in slog prilagodite po želji.
7. Skrijte objekte, ki niso potrebni za prikaz rezultata.
:::

## Zaporedja

Ukaz `Sequence()` omogoča ustvarjanje zaporedij objektov v GeoGebri. Splošna oblika ukaza je `Sequence(<izraz>, <spremenljivka>, <začetek>, <konec>, <korak>)`, kjer je `<izraz>` izraz (običajno ukaz GeoGebre), ki ga želimo ponoviti, `<spremenljivka>` spremenljivka, ki se spreminja v zaporedju, `<začetek>` in `<konec>` določata obseg vrednosti spremenljivke, `<korak>` pa, za koliko se spremenljivka poveča v vsakem koraku.

Različice ukaza so:

- `Sequence(<konec>)`: ustvari zaporedje števil od 1 do `<konec>`,
- `Sequence(<začetek>, <konec>)`: ustvari zaporedje števil od `<začetek>` do `<konec>`,
- `Sequence(<izraz>, <spremenljivka>, <začetek>, <konec>)`: ustvari zaporedje s privzetim korakom 1.

:::{exercise}
:label: ex_sequences-1

Ustvarite zaporedje točk na krožnici s središčem v izhodišču in polmerom 3, kjer so točke enakomerno razporejene po krožnici. Uporabite ukaza `Sequence()` in `Rotate()`. Število točk naj bo 12.
:::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

:::{solution} ex_sequences-1
:class: tip dropdown
1. Z ukazom `c=Circle((0,0), 3)` ustvarite krožnico s središčem v izhodišču in polmerom 3.
2. Ustvarite točko $P=(3,0)$.
3. Z ukazom `Sequence(Rotate(P, i*(2*pi)/12), i, 0, 11)` ustvarite zaporedje točk, ki jih dobimo z vrtenjem točke $P$ okoli izhodišča za kote $i\cdot\frac{2\pi}{12}$, kjer je $i=0, 1, \dots, 11$. Uporabite lahko tudi ukaz `Sequence(Rotate(P, i*30°), i, 0, 11)`, kjer je kot podan v stopinjah.
:::

::::{exercise}
:label: ex_sequences-2
Z ukazom `Sequence()` v GeoGebri ustvarite naslednjo konstrukcijo. Konstrukcija vsebuje daljice, ki povezujejo točko $(10,0)$ s točkama $(0,1)$ in $(0,-1)$, točko $(9,0)$ s točkama $(0,2)$ in $(0,-2)$ in tako naprej do točke $(1,0)$, ki jo povezujeta daljici s točkama $(0,10)$ in $(0,-10)$, ter podoben vzorec na levi strani.

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/tbecwvzw/width/1140/height/700/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="570", height="350px", allowfullscreen=True)
:::

::::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

:::{solution} ex_sequences-2
:class: tip dropdown
1. Ukaz `Sequence(Segment((10-i,0),(0,i+1)),i,0,9)` ustvari daljice v prvem kvadrantu.
2. Podobno ukaz `Sequence(Segment((10-i,0),(0,-(i+1))),i,0,9)` ustvari daljice v četrtem kvadrantu.
3. Ukaz `Sequence(Segment((i-10,0),(0,i+1)),i,0,9)` ustvari daljice v drugem kvadrantu.
4. Na koncu ukaz `Sequence(Segment((i-10,0),(0,-(i+1))),i,0,9)` ustvari daljice v tretjem kvadrantu.

Konstrukcijo lahko odprete tudi [v GeoGebri](https://www.geogebra.org/classic/tbecwvzw).
:::

Ukaz `Sequence()` ustvari zaporedje objektov. Če želimo iz zaporedja izbrati posamezen objekt, uporabimo ukaz `Element(<zaporedje>, <indeks>)`, kjer je `<zaporedje>` zaporedje objektov, `<indeks>` pa indeks objekta, ki ga želimo izbrati (indeksi se začnejo pri 1).

Če želimo namesto zaporedja dobiti več samostojnih objektov, lahko uporabimo naslednji način:

1. Z ukazom `Sequence()` ustvarimo zaporedje objektov, npr. z ukazom `kroznice = Sequence(Circle((0,0), i), i, 1, 5)` zaporedje krožnic s polmeri od 1 do 5.
2. Z ukazoma `Sequence()` in `Element()` ustvarimo zaporedje ukazov za vsako krožnico, npr. z ukazom `kroU = Sequence("K_{"+i+"} = Element(kroznice, "+i+")", i, 1, 5)`. Tako dobimo zaporedje z imenom `kroU`, v katerem so ukazi `K_{1} = Element(kroznice, 1)`, `K_{2} = Element(kroznice, 2)` itd.
3. Na koncu vse ukaze izvedemo z ukazom `Execute(kroU)`.

:::{exercise}
:label: ex_sequences-3
1. Skrijte štiri zaporedja, ki ste jih ustvarili v [prejšnji nalogi](#ex_sequences-2), tako da v algebrskem oknu kliknete krogec levo od njihovih imen.
2. Z zgoraj opisanim načinom ustvarite 40 samostojnih daljic namesto štirih zaporedij. Poskrbite, da bodo imena daljic sledila vzorcu `L_{1}`, `L_{2}`, ..., `L_{40}`.
:::

:::{margin}
[Seznam nalog](#08_geogebraDinGeometrija_vaje)
:::

:::{solution} ex_sequences-3
:class: tip dropdown
1. Predpostavimo, da se zaporedja imenujejo `zap1`, `zap2`, `zap3` in `zap4`.
2. Z ukazom `vseDaljice=Join(zap1, zap2, zap3, zap4)` štiri zaporedja združimo v eno samo zaporedje `vseDaljice`.
3. Z ukazom `daljiceU=Sequence("L_{"+i+"} = Element(vseDaljice, "+i+")", i, 1, 40)` ustvarimo zaporedje ukazov za vsako daljico.
4. Na koncu ukaze izvedemo z ukazom `Execute(daljiceU)`.
:::

Na ta način lahko izvedemo tudi ukaze, ki ne ustvarijo novih objektov. Na primer z ukazom
`barv=Sequence("SetDynamicColor(L_{"+i+"}, random(), random(), random(), 0.5)", i, 1, 40)` ustvarimo zaporedje ukazov, ki vsaki daljici nastavijo naključno barvo, z ukazom `Execute(barv)` pa te ukaze izvedemo in tako nastavimo barve vseh daljic naenkrat. *Poskusite sami!*

---

Zaporedja in drsniki postanejo zelo močna orodja, ko jih kombiniramo. Z drsnikom lahko na primer določimo število objektov v zaporedju in tako ustvarimo dinamično konstrukcijo, ki se spreminja glede na vrednost drsnika. Ta način bomo raziskali v naslednjih nalogah.

(08_geogebraDinGeometrija_vaje)=
## Naloge

Tukaj so naloge osmega poglavja:

- [ ] [Naloga %s](#ex-paralelogram): Ploščina paralelograma s točko na objektu.
- [ ] [Naloga %s](#ex-drsniki-1): Drsnika za naklon premice in njeno presečišče z osjo $y$.
- [ ] [Naloga %s](#ex-drsniki-2): Trikotniška neenakost z dinamičnimi barvami.
- [ ] [Naloga %s](#ex-drsniki-3): Animacija točk z drsniki.
- [ ] [Naloga %s](#ex-drsniki-4): Seštevanje celih števil z drsnikoma.
- [ ] [Naloga %s](#ex_sequences-1): Zaporedje točk na krožnici.
- [ ] [Naloga %s](#ex_sequences-2): Vzorec daljic z ukazom `Sequence()`.
- [ ] [Naloga %s](#ex_sequences-3): Samostojni objekti iz zaporedja z ukazoma `Element()` in `Execute()`.
- [ ] [Naloga %s](#ex-gauss): Znani rezultat v konstrukciji.

::::{exercise}
:label: ex-gauss
Oglejte si naslednjo konstrukcijo v GeoGebri. Kateri znani rezultat prikazuje?
Konstrukcijo ustvarite znova in ji dodajte potrebne elemente, da bo čim bolj razumljiva glede na izračun, ki ga prikazuje.

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/f3he3pxy/width/700/height/724/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/true/rc/false/ld/false/sdz/true/ctl/false", width="570", height="590", allowfullscreen=True)
:::

::::

::::{exercise} Domača naloga
:label: ex_sequences-4
:nonumber:
Ustvarite dinamično konstrukcijo, ki z drsnikoma določa vrednosti dveh celih števil med $1$ in $10$, z ukazom `Sequence()` pa ustvari zaporedje točk v ravnini, ki prikazuje zmnožek teh dveh števil kot pravokotnik iz točk.
Navdih lahko poiščete v naslednji konstrukciji:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/nkczhbrd/width/800/height/800/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/true/ctl/false", width="570", height="570", allowfullscreen=True)
:::

::::

<!-- :::{solution} ex_sequences-4
:class: tip dropdown
Lahko uporabite naslednje korake za ustvarjanje te konstrukcije:
1. Ustvarite drsnika `a` in `b` z lastnostmi: `Min=1`, `Max=10`, `Increment=1`.
2. Upoštevajte da ukaz `Sequence((i,j),i,1,a)` ustvari zaporedje točk v dani vrstici z drugim koordinato `j`. 
3. Uporabite ukaz `točke=Sequence(Sequence((i,j),i,1,a),j,1,b)` za ustvarjanje zaporedja točk v pravokotniku z dolžino `a` in širino `b`.
5. Z uporabo ukaza `FormulaText("$"+a+"\times"+b+"="+(a*b)+"$")` ustvarite dinamično besedilo, ki prikazuje rezultat množenja `a` in `b`.
6. Uredite položaj besedila in slog po želji.

Lahko odprete to konstrukcijo v GeoGebri [tukaj](https://www.geogebra.org/classic/nkczhbrd).

::: -->

::::{exercise} Domača naloga
:label: ex-circleArea
:nonumber:
Ustvarite dinamično konstrukcijo, ki prikazuje izračun ploščine kroga. Z drsnikom določite število krožnih izsekov, na katere razrežemo krog.
Navdih lahko poiščete v naslednji konstrukciji:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/rzqs7ets/width/1512/height/884/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/false/rc/false/ld/false/sdz/false/ctl/false", width="570", height="333px", allowfullscreen=True)
:::

::::

<!-- :::{solution} ex-circleArea
:class: tip dropdown
Koraki za ustvarjanje te konstrukcije so naslednji:
1. Ustvarite drsnik `n` z lastnostmi `Min=1`, `Max=100`, `Increment=1`. Drsnik `n` bo določal število krožnih izsekov ($2n$).
2. Ustvarite krožni izsek s središčem v izhodišču in polmerom $1$:
   - Ustvarite točko $A=(1,0)$.
   - Z ukazom `B=Rotate(A, <kot>)` ustvarite točko $B$ (kot izračunajte iz števila izsekov $2n$).
   - Z orodjem <img src="./geogebra/images/32px-Mode_circlesector3.svg.png" class="inline" width="22px"> *Circular Sector* (*Krožni izsek*) oziroma ukazom `CircularSector((0,0), A, B)` ustvarite krožni izsek.
3. Z ukazoma `Sequence` in `Rotate` ustvarite zaporedje $2n$ krožnih izsekov.
4. Z ukazom `Translate` izseke premaknite tako, da sestavijo približek pravokotnika. Premik morate natančno izračunati glede na kot in število izsekov.
5. Opazujte, kako je približek pri večjih vrednostih `n` vedno bolj podoben pravokotniku s stranicama $\pi r$ in $r$.
::: -->

::::{exercise} Domača naloga
:label: ex_pythagoras
:nonumber:

Ustvarite konstrukcijo v GeoGebri, ki z drsniki prikazuje dokaz Pitagorovega izreka.
Navdih lahko poiščete v naslednji konstrukciji:

:::{code-cell} python
:tags: remove-input
IFrame("https://www.geogebra.org/material/iframe/id/hcpn8ym4/width/1140/height/884/border/888888/sfsb/true/smb/false/stb/false/stbh/false/ai/false/asb/false/sri/true/rc/true/ld/false/sdz/false/ctl/false", width="570", height="442", allowfullscreen=True)
:::

::::

<!-- :::{solution} ex_pythagoras
:class: tip dropdown
Koraki za ustvarjanje te konstrukcije so naslednji:
1. Ustvarite točki $A$ in $B$.
2. Z orodjem <img src="./geogebra/images/32px-Mode_semicircle.svg.png" class="inline" width="22px"> *Semicircle through 2 Points* (*Polkrožnica*) oziroma ukazom `Semicircle(A, B)` ustvarite polkrožnico s premerom $AB$.
3. Ustvarite točko $C$ na polkrožnici. Trikotnik $ABC$ je pravokoten s pravim kotom pri točki $C$ (zakaj?). Če želite, lahko pravi kot prikažete z orodjem <img src="./geogebra/images/32px-Mode_angle.svg.png" class="inline" width="22px"> *Angle* (*Kot*).
4. Nad vsemi tremi stranicami trikotnika ustvarite kvadrate, ki ležijo zunaj trikotnika, npr. z ukazom `Polygon(A, C, 4)`. Če kvadrat nastane na napačni strani stranice, zamenjajte vrstni red točk.
5. Ustvarite naslednje premice:
   - premico skozi $C$, pravokotno na $AB$,
   - nosilko stranice kvadrata nad $AC$, ki leži nasproti stranice $AC$,
   - nosilko stranice kvadrata nad $BC$, ki leži nasproti stranice $BC$.

   Vse tri premice se sekajo v isti točki, ki jo označimo z $J$.
6. Ustvarite kopijo kvadrata nad $AC$ in kopijo kvadrata nad $BC$.
7. Kopiji z drsnikom animirajte tako, da stranico, ki leži nasproti stranice $AC$ (oziroma $BC$), premikate po njeni nosilki, dokler njeno oglišče ne doseže točke $J$. Kvadrata se pri tem preoblikujeta v paralelograma z enako ploščino (zakaj?). To je prva animacija v konstrukciji.
8. Ustvarite paralelograma nad stranicama $AC$ in $BC$, ki predstavljata končni položaj kopij kvadratov.
9. Paralelograma imata skupno stranico, ki leži na premici skozi $C$. To stranico z drugim drsnikom premikajte po tej premici, dokler točka $C$ ne doseže stranice $AB$. Paralelograma se pri tem preoblikujeta v pravokotnika, ploščina pa se spet ne spremeni. To je druga animacija v konstrukciji.
10. Pravokotnika skupaj tvorita kvadrat s stranico $AB$. Ustvarite ta kvadrat in ga s tretjim drsnikom premikajte, dokler se ne prekrije s kvadratom nad stranico $AB$ (tretja animacija v konstrukciji).
::: -->
