# Hogyan kérdezz nehéz döntésről

A `SKILL.md` 2. része a kérdés rövid alakja; ez a fájl a nehéz döntéshez, a döntés-előkészítő irathoz és a
kérdéslistához egészíti ki.

## 1. A cél

A cél kettős: a felhasználó csak a kérdést olvasva dönteni tudjon, és észrevegye a rossz javaslatot. A könnyű döntés a
kérdéslistában is a rövid alak mezőiből áll.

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

**A tét szabálya.** Védelemről szóló döntésnél a tét az esély és a kár együtt, nem a kár magában. Elhanyagolható
esélynél a tét kicsi, akármekkora volna a kár. Ha a baj ritka
vagy várható, a kár dönt: a tét kicsi, ha a kár csekély, vagy ma is kijavítható; közepes, ha számottevő; nagy, ha
súlyos vagy visszafordíthatatlan. A tét után az áll, mennyire fordítható vissza maga a döntés.

**A mezők forrása.** A három védelmi mező állításai is forrásjelölést kapnak, a tagadó állítások is („semmi nem
véd”). Amit a forrás nem mond meg, az „feltevés” jelölést kap, vagy „nem ismert” áll a helyén. A mező kedvéért tényt
nem találsz ki. Egy tényt egyszer mondasz ki teljesen; a többi mező röviden utal rá.

## 3. A lehetőségek teljes alakja

Minden lehetőség ugyanabban a sorrendben áll:
1. a jelleg, ha áll;
2. mi történik; védelemről szóló döntésnél az is, mit tesz a bajjal: megelőzi, ritkábbá teszi, enyhíti a következményét,
   vagy nem változtat rajta;
3. *Mellette:* és *Ellene:*, a rövid alak szerint: minősítő szó (fölösleges, túlzott, jobb) és összevetés nélkül,
   mindegyiknél ugyanolyan konkrétan;
4. *Munka:* ha van; a mérete (kicsi, közepes vagy nagy), és hogy hol (modul, osztály, fájl);
5. *Mivel jár:* ha a lehetőség védelmet vagy más új elemet vezet be. Hány új fogalom, beállítás vagy fájl tartozik
   hozzá; eltér-e a szabványtól vagy a tervtől; okozhat-e új hibát; mennyibe kerülne később kivenni. A már elkészült
   védelem munkája nulla, de azt, hogy mivel jár, ugyanúgy kimondod.

A *Mellette* nem azt mondja meg, mit csinál a rendszer:
- Rossz: „*Mellette:* a fizetés háromszor újrapróbálkozik.”
- Jó: „*Mellette:* átmeneti hiba miatt nem vész el rendelés.”

**A jelleg** a megoldás fajtáját és árát mondja meg; az árat az *Ellene* sor teszi konkréttá:
- „Tartós megoldás, most több munka.”: megszünteti a baj okát; az *Ellene*: mennyi munka most, és mi új kerül a
  rendszerbe.
- „Gyors megoldás, később fizetünk érte.”: most olcsó, a baj egy része marad; az *Ellene*: mit kell később pótolni, és
  mi váltja ki.
- „Halasztás, a baj marad.”: most semmi nem változik; az *Ellene*: mi marad addig, és milyen gyakran okoz bajt.

Újat nem alkotsz. Ha valamelyik lehetőségre egyik sem illik, a jelleg mindegyiknél elmarad. Védelemről szóló döntésben
jelleg nem áll: ott a védelem mércéje dönt.

**Ami kiesett.** Lehetőséget csak mért vagy olvasott tény zárhat ki: az, hogy nem éri el a célt, vagy szabályba ütközik.
Feltevés, külső ismeret és az, hogy gyengébbnek tartod, nem zár ki. A kérdés egy mondatban megnevezi, a ténnyel és a
forrásával: „Kiesett: a teljes törlés, mert a könyvelő a tételeket nyolc évig kéri (olvasva: a könyvelő levele).” A
legerősebb másik megoldás a lehetőségek között vagy ebben a mondatban áll. Ha így egy lehetőség marad, nem kérdezel:
feltevés.

**Egy kérdés egy döntés:** az alkérdés külön kérdést kap, saját lehetőségekkel.

## 4. A javaslat sorai

**Ellenpróba.** A kérdés előtt leírod magadnak az elvetett lehetőség legerősebb változatát, és azt a tényt, amely
mellett az nyerne. Ebből lesz a javaslat második mondata és a *Mitől változna* sor. Az ellenpróba lehetőséget nem zár
ki.

**Cáfoló.** Ha a döntés nehezen fordítható vissza, és a tét közepes vagy nagy, a kész kérdést cáfoló is megkapja:
subagent (külön indított munkamenet), amely a javaslatot támadja. Ellenvetéseket tesz, megírja az elvetett lehetőség
legerősebb változatát, és ellenőrzi a kizárások és a döntő érv forrásjelölését. A javaslatot nem írja át: te döntöd el,
melyik ellenvetést fogadod el. A jelentése a legerősebb ellenérvével zárul; ez a kérdésbe kerül, a javaslat után,
átfogalmazás nélkül, a mondatkorláton felül: „A cáfolat után megmaradt ellenérv: ….” Az ellenérv csak akkor marad el, ha
mért vagy olvasott tény megcáfolja. Azt, hogy a javaslat a cáfolatot kiállta, nem írod oda. Ha a cáfolat után mást
ajánlasz, az új javaslat új cáfolót kap.

**A javaslat két mondata.** A döntő érv az egy-két tény, amelyen a javaslat múlik. A második mondat a legerősebb másik
lehetőség legnagyobb előnyét nevezi meg, nem mellékeset: „A (b) …, de nem ez dönt, mert ….” Ha a leírások jelleggel
kezdődnek, a döntő érv után (az ablakban a név után) ez áll: „igényes, egyedi szoftverhez egy tapasztalt fejlesztő ezt
választaná”. Ha a helyzet miatt mást ajánlasz (például szorít a határidő), a fejlesztő választását is kimondod, az
eltérés okával.

A sorok a rövid alak sorrendjében állnak; ahhoz képest:
- *Hasonló korábbi döntés* (a *Mitől változna* után): mit döntött hasonló esetben az, aki most dönt, és a javaslat
  igazodik-e hozzá. Ha nem ismert, a sor elmarad;
- *Ára:* egy mondatban kimondja, miről mondunk le; az *Ellene* sorra visszamutatni nem elég, a tartalmát itt
  megismétled. Ha a javaslat nem véd egy baj ellen, a vállalt kockázatot is itt mondod ki.

**Ha új védelem nem ajánlható** (`SKILL.md`, 2. rész, a mérce), új védelem nélküli lehetőséget ajánlasz: ilyen a „nem
változtatunk”, és az is, amelyik meglévő eszközzel oldja meg a bajt.

## 5. A kérdés-eszköz (`AskUserQuestion`) mezői

A rövid alakhoz képest:
- **`question`:** védelemről szóló döntésnél a tét előtt a három védelmi mező tartalma áll, röviden; kettő egy mondatba
  is kerülhet. Hat mondat kb. 450, nyolc kb. 700 karakter.
- **A javaslat az ablakban** a rövid alak példája szerint áll; a ★ és a betű itt nem. Forrásjelölést legalább az a tény
  kap, amelyen a javaslat vagy a kizárás múlik.
- **`header`:** a téma köznapi szóval, legfeljebb 12 karakter. **`label`:** legfeljebb 5 szó, az „(ajánlott)” szóval
  együtt. **`description`:** a 35 szó kb. 230 karakter; a *Munka* és a *Mivel jár* lényege az „Ellene” sorba kerül, az
  ajánlottnál az *Ára* lényege is (védelemnél a vállalt kockázat). A „mi történik” mondat csak akkor áll, ha a névből
  nem derül ki.
- **A lehetőségek száma** kettő vagy három, legfeljebb négy.
- **`preview`:** csak akkor áll, ha a döntés tárgya két változat, amelyet egymás mellett kell látni.
- **Ami a döntéshez kell, az ablakban áll.** A válaszban az ablak előtt legfeljebb az előkészítő irat elérési útja áll.

Subagent nem kérdezhet. A kérdést az eszköz mezőivel a jelentésébe írja, és a fő munkamenet teszi fel.

## 6. A kérdéslista-tétel és a szöveges kérdés

A kérdéslistában és a döntés-előkészítő iratban a kérdés így áll:
- A cím maga a kérdés, félkövéren. Utána az áll, ki dönt, ha nem a felhasználó, és
  meddig kell a válasz, ha határideje van.
- Minden mező külön bekezdés, a nevével kezdve. A tét után egy mondat kimondja, mi változik a választól.
- Ha van, a *Kiesett* mező a tét után, a lehetőségek előtt áll, külön bekezdésben.
- A lehetőségek listában állnak, a 3. pont sorrendjében: „- **(a) <név>.** …”. A lehetőség szövegében más lehetőség
  betűje nem áll.
- Üres sor után a javaslat és a sorai (4. pont).

Ha a projektednek saját kérdéslista-sablonja van, azt követed. Ha a szöveg hosszabb, mint amennyit a sablon vagy az
ablak korlátja megenged, a helyzet részleteiből rövidítesz. Amit a szabály kér (mező, „Kiesett” mondat, a lehetőségek
két sora, a javaslat mondatai és sorai), azt nem hagyod el. Több kérdés sorszámot kap, és a végén egy
sor megmondja, hogyan lehet röviden felelni: „1 = (a), 2 = (b)”.

## 7. Minta

Védelemről szóló döntés; a javaslat a „nem változtatunk”.

**A kérdés-eszközön:**
- `question`: „A bolt a számlákat a számlázó szolgáltatónál állítja ki, és egy példányt a saját tárhelyén is őriz. Ha
  egy számla végleg elvész, a bolt bírságot kaphat (külső ismeret). Ma két, külön helyen őrzött példány véd: ha a saját
  tárhely elvész, a számlák a szolgáltatótól visszatölthetők (olvasva: a szolgáltató leírása). Annak az esélye, hogy a
  kettő egyszerre vész el, elhanyagolható, ezért a tét kicsi. A döntés viszont nehezen fordítható vissza, mert a felhőbe
  került adatot igazoltan törölni kell. Javaslat: marad a két példány. A harmadik akkor is megőrizné a számlát, ha kettő
  elvész, de nem ez dönt, mert ahhoz két független hibának kell egybeesnie (feltevés). Kerüljön-e harmadik példány
  felhőtárhelyre?”
- `header`: „Számlák”
- „Marad a két példány (ajánlott)”: „Mellette: nem kell felhőszolgáltató, és a vásárlók neve és címe nem kerül új
  helyre. Ellene: ha a két példány egyszerre vész el, a számla végleg elvész.”
- „Harmadik példány felhőtárhelyen”: „Mellette: a számla akkor is megmarad, ha két példány elvész. Ellene: közepes
  munka; a vásárlók neve és címe új helyre kerül, és szerződés kell a felhőszolgáltatóval.”

**Szöveges kérdésként** (a cím alatti rész egyben a kérdéslista-tétel törzse):

```
**Kerüljön-e a számlákból harmadik példány felhőtárhelyre, vagy maradjon a két példány?**

*Mi a helyzet:* a bolt minden rendelésről számlát állít ki a számlázó szolgáltatónál, és egy példányt a saját tárhelyén is őriz (olvasva: a számlázás kódja).

*Mi a baj:* ha az adóhatóság egy végleg elveszett számlát kér, a bolt bírságot kaphat (külső ismeret).

*Mi véd már ma:* két, külön helyen őrzött példány; a számlázó szolgáltatóé újra letölthető (olvasva: a szolgáltató leírása). Megítélésem szerint ez elég, mert a két példány egyszerre aligha vész el.

*Mi történik, ha nem teszünk semmit:* a saját tárhely elvesztését egy vásárló jelzi, amikor nem tudja letölteni a számláját (feltevés). A számlákat ekkor a szolgáltatótól töltjük vissza; ennek az idejét nem mértem meg.

*Esély:* elhanyagolható (feltevés): számla csak akkor vész el végleg, ha a két példány egyszerre vész el.

*Mi a tét:* kicsi: a kár nagy volna, de az esélye elhanyagolható. A harmadik példányt nehéz megszüntetni, mert a kikerült nevet és címet a felhőszolgáltatónál igazoltan törölni kell. A választól az függ, kikerül-e a vásárlók neve és címe egy felhőszolgáltatóhoz.

- **(a) Marad a két példány.** A bajon nem változtat. *Mellette:* nem kell felhőszolgáltató, és a vásárlók neve és címe nem kerül új helyre. *Ellene:* ha a két példány egyszerre vész el, a számla végleg elvész.
- **(b) Harmadik példány felhőtárhelyen.** Egy éjszakánként futó feladat a számlákat egy felhőszolgáltatóhoz is átmásolja; a bajt ez még ritkábbá teszi. *Mellette:* a számla akkor is megmarad, ha két példány elvész. *Ellene:* a vásárlók neve és címe egy harmadik helyre is kikerül. *Munka:* közepes, egy új feladat az `invoice-store` modulban. *Mivel jár:* szerződés a felhőszolgáltatóval; a vásárló törlési kérését egy harmadik helyen is teljesíteni kell; a másolás hibáit figyelni kell.

**Javaslat: ★ (a)**, mert számla csak akkor vész el végleg, ha két független hiba egybeesik (feltevés). A (b) akkor is megőrizné a számlát, de nem ez dönt, mert ehhez a vásárlók nevét és címét új helyre kellene adni.
*Mitől változna:* ha a számlázó szolgáltató csak rövid ideig őrizné a számlákat, a (b) volna a jobb. Azt nem néztem meg, meddig őrzi.
*Miért nem túlzás:* a meglévő két példány a célhoz elég.
*Ára:* vállaljuk azt az elhanyagolható esélyt, hogy a két példány egyszerre vész el, és egy számla végleg elvész.
```
