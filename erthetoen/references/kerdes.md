# Hogyan kérdezz nehéz döntésről

A `SKILL.md` 2. része a kérdés rövid alakja. Ez a fájl azzal egészíti ki, ami a nehéz döntéshez, a döntés-előkészítő
irathoz és a kérdéslistához kell.

## 1. Mikor kell ez a fájl, és mi a cél

Hogy mikor kell, azt a `SKILL.md` 2. részében a „Könnyű és nehéz döntés” mondja meg. A cél kettős: a felhasználó
csak a kérdést olvasva dönteni tudjon, és észrevegye a rossz javaslatot. A gyakorlatban az ajánlottat választja. A
rossz javaslatot ezért csak két dologból veheti észre: az elvetett lehetőségek elfogulatlan leírásából, és a
javaslat mögött álló, ellenőrizhető tényekből. Könnyű döntés tétele a kérdéslistában is a rövid alak mezőiből áll.

## 2. A mezők teljes alakja

A mezők a rövid alak sorrendjében állnak. A *Mi a helyzet* mezőben az eset után az áll, mi van ma a tervben és a
kódban, és mit mutat a mérés.

**Védelemről szóló döntésnél** a tét előtt három további mező áll. Más döntésnél ez a három mező kimarad.
- *Mi véd már ma:* ami ma megelőzi a bajt, vagy amivel ma kijavítható; és hogy ez a vizsgált esetben elég-e. Az
  „elég” a te megítélésed, ezért az okát is megmondod. Ha semmi nem véd, azt mondod ki.
- *Mi történik, ha nem teszünk semmit:* a konkrét következmény; ki veszi észre, és mikor; mennyi munkával javítható
  ki. Már elkészült védelemnél a mező azt mondja meg, mi történne nélküle.
- *Esély:* elhanyagolható, ritka vagy várható; utána az áll, mi mindennek kell megtörténnie a bajhoz.
  - *elhanyagolható:* legalább két, egymástól független, magában is ritka hibának kell egybeesnie;
  - *ritka:* egyetlen hiba vagy tévedés elég hozzá, de a szokásos működésnek nem része;
  - *várható:* a szokásos működésben előbb-utóbb bekövetkezik (például betelik a tárhely).

**A tét szabálya.** Védelemről szóló döntésnél a tét az esély és a kár együtt, nem a kár magában: „kicsi: a kár nagy
volna, de az esélye elhanyagolható”. Elhanyagolható esélynél a tét kicsi, akármekkora volna a kár. Ha a baj ritka
vagy várható, a kár dönt: a tét kicsi, ha a kár csekély, vagy ma is kijavítható; közepes, ha számottevő; nagy, ha
súlyos vagy visszafordíthatatlan. A tét után az áll, mennyire fordítható vissza maga a döntés.
- Rossz: „*Mi a tét:* nagy: a számlák elveszhetnek, és ez bírsággal jár.” (az esély és a meglévő védelem hiányzik)

**A mezők forrása.** A három védelmi mező állításai is forrásjelölést kapnak, a tagadó állítások is („semmi nem
véd”). Amit a forrás nem mond meg, az „feltevés” jelölést kap, vagy „nem ismert” áll a helyén. A mező kedvéért tényt
nem találsz ki. Egy tényt egyszer mondasz ki teljesen; a többi mező röviden utal rá.

## 3. A lehetőségek teljes alakja

Minden lehetőség ugyanabban a sorrendben áll, hogy összevethetők legyenek:
1. mi történik; védelemről szóló döntésnél az is, mit tesz a bajjal: megelőzi, ritkábbá teszi, enyhíti a
   következményét, vagy nem változtat rajta;
2. az indoklás, a rövid alak szerint. Az elvetettnél a „mert” a célhoz mér: mit nem ér el a lehetőség, vagy mit tesz
   hozzá fölöslegesen. Az „igaz” nélkül a kérdés egyoldalú;
3. *Munka:* ha van; a mérete (kicsi, közepes vagy nagy), és hogy hol (modul, osztály, fájl);
4. *Mivel jár:* ha a lehetőség védelmet vagy más új elemet vezet be. Hány új fogalom, beállítás vagy fájl tartozik
   hozzá; eltér-e a szabványtól vagy a tervtől; okozhat-e új hibát; mennyibe kerülne később kivenni. A már
   elkészült védelem munkája nulla, de azt, hogy mivel jár, ugyanúgy kimondod.

A *Mellette* azt mondja meg, mit nyerünk a lehetőséggel, nem azt, mit csinál a rendszer:
- Rossz: „*Mellette:* a fizetés háromszor újrapróbálkozik.”
- Jó: „*Mellette:* átmeneti hiba miatt nem vész el rendelés.”

**Egy kérdés egy döntés:** az alkérdés külön kérdést kap, saját lehetőségekkel.

## 4. A javaslat sorai

A „**Javaslat: ★ (x)**, mert …” sorban a „mert” után a következtetés áll, egy mondatban. Alatta, ebben a
sorrendben, külön sorban: *Döntő érv*, *Mitől változna*, *Hasonló korábbi döntés*, *Miért nem túlzás*, *Ára*,
*Másik álláspont*. A további sorok:
- *Döntő érv:* az egy-két tény, amelyen a javaslat múlik, forrásjelöléssel;
- *Hasonló korábbi döntés:* mit döntött hasonló esetben az, aki most dönt, és a javaslat igazodik-e hozzá.
  Ha nem ismert, a sor elmarad;
- *Ára:* a hátrányra elég utalni, ha az ajánlott *Ellene (vállaljuk)* sora már kimondta. Ha a javaslat nem véd egy
  baj ellen, a vállalt kockázatot itt kimondod.

**A cél nem a legrosszabb eset kivédése,** hanem annak a bajnak az elhárítása, amelynek az esélye nem
elhanyagolható. Ha a mérce (`SKILL.md`, 2. rész) szerint új védelem nem ajánlható, új védelem nélküli lehetőséget
ajánlasz. Ilyen a „nem változtatunk”, és az is, amelyik meglévő eszközzel oldja meg a bajt. A legrosszabb eset
ugyanis mindig elképzelhető, a védelemnek pedig magának is van ára és hibája.

## 5. A kérdés-eszköz (`AskUserQuestion`) mezői

| Mező | Mi kerül bele |
|---|---|
| `question` | egy-egy mondatban: a helyzet, az esettel kezdve; a baj; védelemről szóló döntésnél a három védelmi mező; a tét, és hogy visszafordítható-e a döntés; mi változik a választól; a végén maga a döntés, a lehetőségeket megnevezve |
| `header` | a téma köznapi szóval, legfeljebb 12 karakter |
| `label` | a rövid alak szerint; 1–5 szó, az „(ajánlott)” szón felül |
| `description` | a 3. pont sorrendjében; az ajánlott végén „Ezt ajánlom, mert …” (a döntő érv forrásjelöléssel, és az, hogy miért nem túlzás), „Változna, ha …” (azzal, melyik lehetőség volna akkor a jobb), és ha ismert, „Korábbi döntés: …”; annak az elvetettnek a végén, amely alig marad el az ajánlottól: „Akkor jobb, ha …” |
| `preview` | csak akkor, ha két változatot egymás mellett kell látni |

Az *Ára* az ablakban az ajánlott „Ellene (vállaljuk)” része. Subagent (külön indított munkamenet) nem kérdezhet. A
kérdést az eszköz mezőivel a jelentésébe írja, és a fő munkamenet teszi fel.

## 6. A kérdéslista-tétel és a szöveges kérdés

A kérdéslistában (a nyitott kérdések fájljában) és a döntés-előkészítő iratban a kérdés így áll:
- A cím maga a kérdés, félkövéren: a döntés itt előre kerül. Utána az áll, ki dönt, ha nem a felhasználó, és
  meddig kell a válasz, ha határideje van.
- Minden mező külön bekezdés, a nevével kezdve. A tét után egy mondat kimondja, mi változik a választól.
- A lehetőségek listában állnak, a 3. pont sorrendjében: „- **(a) <név>.** …”.
- Üres sor után a javaslat és a sorai (4. pont).

Ha a projektednek saját kérdéslista-sablonja van, azt követed. Ha a tétel hosszabb, mint amennyit a sablon
megenged, a mezőket rövidíted, a helyzet részleteivel kezdve. Mezőt nem hagysz el: az olvasó az esélyből, a meglévő
védelemből, a lehetőségek indoklásából és a *Mitől változna* sorból dönt. Több kérdés sorszámot kap, és a végén egy
sor megmondja, hogyan lehet röviden felelni: „1 = (a), 2 = (b)”.

## 7. Minta

Nehezen visszafordítható, védelemről szóló döntés; a javaslat a „nem változtatunk”, mert a baj esélye elhanyagolható.

**A kérdés-eszközön:**
- `question`: „A bolt a számlákat a számlázó szolgáltatónál állítja ki, és egy példányt a saját tárhelyén is őriz
  (olvasva: a számlázás kódja). Egy végleg elveszett számla bírsággal járhat, mert a számlát évekig meg kell őrizni
  (külső ismeret). Ma két, külön helyen őrzött példány véd (olvasva: a számlázó szolgáltató leírása), és ez
  megítélésem szerint elég. Ha a saját tárhely tartalma elvész, a számlákat a számlázó szolgáltatótól töltjük
  vissza (feltevés). A két példány egyszerre is elveszhet, de ennek az esélye elhanyagolható (feltevés). A tét
  ezért kicsi; a harmadik példányt viszont nehéz megszüntetni. A választól az függ, kikerül-e a
  vásárlók neve és címe egy felhőszolgáltatóhoz. Kerüljön-e harmadik példány felhőtárhelyre, vagy maradjon a két
  példány?”
- `header`: „Számlák”; a két `label`: „Marad a két példány (ajánlott)” és „Harmadik példány felhőtárhelyen”.
- A két `description` a szöveges alak (a) és (b) tétele, a név nélkül; az ajánlotté az 5. pont két záró mondatával.

**Szöveges kérdésként** (a cím alatti rész egyben a kérdéslista-tétel törzse):

```
**Kerüljön-e a számlákból harmadik példány felhőtárhelyre, vagy maradjon a két példány?**

*Mi a helyzet:* a bolt minden rendelésről számlát állít ki a számlázó szolgáltatónál, és egy példányt a saját tárhelyén is őriz (olvasva: a számlázás kódja).

*Mi a baj:* ha az adóhatóság egy végleg elveszett számlát kér, a bolt bírságot kaphat (külső ismeret: a számlát évekig meg kell őrizni).

*Mi véd már ma:* két, külön helyen őrzött példány; a számlázó szolgáltatóé bármikor újra letölthető (olvasva: a számlázó szolgáltató leírása). Megítélésem szerint ez elég, mert a két példány egyszerre aligha vész el.

*Mi történik, ha nem teszünk semmit:* a saját tárhely elvesztését egy vásárló jelzi, amikor nem tudja letölteni a számláját (feltevés). A számlákat ekkor a számlázó szolgáltatótól töltjük vissza; ennek az idejét nem mértem meg.

*Esély:* elhanyagolható (feltevés): számla csak akkor vész el végleg, ha a két példány egyszerre vész el.

*Mi a tét:* kicsi: a kár nagy volna, de az esélye elhanyagolható. A harmadik példányt nehéz megszüntetni, mert a kikerült nevet és címet a felhőszolgáltatónál igazoltan törölni kell. A választól az függ, kikerül-e a vásárlók neve és címe egy felhőszolgáltatóhoz.

- **(a) Marad a két példány.** A bajon nem változtat. *Mellette:* nem kell felhőszolgáltató, és a vásárlók neve és címe nem kerül új helyre. *Ellene (vállaljuk):* ha a saját tárhely tartalma elvész, a vásárlók a visszatöltésig nem érik el a számláikat.
- **(b) Harmadik példány felhőtárhelyen.** Egy éjszakánként futó feladat a számlákat egy felhőszolgáltatóhoz is átmásolja; a bajt ez még ritkábbá teszi. Nem ez a jó, mert új elemet vezet be egy elhanyagolható esélyű baj ellen; igaz, a számla akkor is megmaradna, ha két példány elvész. *Munka:* közepes, egy új feladat az `invoice-store` modulban. *Mivel jár:* szerződés a felhőszolgáltatóval az adatok kezeléséről; a vásárló törlési kérését egy harmadik helyen is teljesíteni kell; a másolás hibáit valakinek figyelnie kell.

**Javaslat: ★ (a)**, mert a két meglévő példány megítélésem szerint elég, a harmadikkal pedig a vásárlók neve és címe egy felhőszolgáltatóhoz is kikerülne.
*Döntő érv:* a számlázó szolgáltató példánya újra letölthető; a forrása a *Mi véd már ma* mezőben áll.
*Mitől változna:* ha a számlázó szolgáltató csak rövid ideig őrizné a számlákat, a (b) volna a jobb. Azt nem néztem meg, meddig őrzi.
*Miért nem túlzás:* semmi új nem kerül a rendszerbe.
*Ára:* az (a) vállalt hátránya, és az az elhanyagolható esély, hogy a két példány egyszerre vész el.
```
