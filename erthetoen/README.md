# erthetoen

Skill a Claude Code-hoz: érthető magyar szöveg és eldönthető kérdés. Két dologban segít:
- **Jól érthető magyar válasz.** Az első mondat a válasz. A szakszó magyarázatot kap, és angolból tükörfordított
  kifejezés nem marad a szövegben. A szöveg annak is érthető, aki a tervet és az előzményt nem tartja fejben.
- **Kérdés, amelyből dönteni lehet.** A kérdés az esettel kezdődik, megmondja a tétet, és azt, mi változik a
  választól. Minden lehetőség indoklást kap; a javaslat azt is kimondja, mitől változna, és mi az ára.

A skill csak szöveg: két fájl és ez a leírás, szkript nélkül. A kódra, a kódkommentre, a commit-üzenetre és a gépnek
szóló promptra nem vonatkozik.

## Telepítés

1. Másold az `erthetoen` mappát a skilljeid közé: `~/.claude/skills/erthetoen/`. A mappában a `SKILL.md`, a
   `references/kerdes.md` és ez a leírás áll.
2. Másold a lenti kivonatot a saját `~/.claude/CLAUDE.md` fájlodba.

A skill magától betöltődik, amikor a modell dokumentumot, hosszabb választ vagy kérdést ír; kérni is lehet:
`/erthetoen`. A kivonat azért kell, mert a skill nem töltődik be minden válasz előtt. A kivonat viszont minden
munkamenetbe betöltődik, így a legfontosabb szabályok akkor is érvényesek.

## A kivonat

```
# Magyar szöveg és kérdés a felhasználónak (az `erthetoen` skill kivonata)

Minden magyar szövegre és minden kérdésre szól, amelyet a felhasználónak írsz (chat, irat, kérdés-eszköz, kérdéslista); a kódra, a kódkommentre, a commit-üzenetre és a gépnek szóló promptra nem.
- **Tükörfordítás nincs:** angol idióma, szókép vagy szókapcsolat szó szerinti magyar mását nem írod le („hosszú farok”, „alacsonyan lógó gyümölcs”); a dolgot kép nélkül mondod meg; átadás előtt minden szövegben megkeresed a szóképeket, a címmel és a kiemelt mondatokkal kezdve.
- **A válasz eleje:** az első mondat a válasz vagy az eredmény, nem a kérdés megismétlése és nem a munkád menete; utána röviden: mi volt a helyzet, és mi változott; ami kész, azt bizonyíték igazolja.
- **Mikor kérdezz:** csak akkor, ha a választól függ, mit teszel, és a válasz sem a kérésből, sem a projektből nem derül ki; amit meg tudsz nézni, azt nem kérdezed; ha nem kérdezel, a döntésedet és az okát javaslatként kimondod, feltevésnek jelölve.
- **Kérdés:** az első mondat az esetet mondja el (ki mit tesz, mi történik), a szakszó és az azonosító utána jön; utána a baj, a tét (kicsi, közepes vagy nagy, és visszafordítható-e a döntés), az, hogy mi változik a választól, végül maga a döntés, a lehetőségeket megnevezve; ha a döntés védelemről szól, a tét előtt áll, mi véd már ma, mi történik, ha nem teszünk semmit, és az esély (elhanyagolható, ritka vagy várható), forrásjelöléssel (mérve, olvasva, külső ismeret, feltevés).
- **Lehetőségek:** legalább két, valóban járható lehetőség; a „nem változtatunk” is az; mind beszédes nevet és indoklást kap: az ajánlottnál *Mellette* és *Ellene (vállaljuk)*, az elvetettnél „Nem ez a jó, mert …; igaz, …”.
- **Javaslat:** a lehetőségek után áll („**Javaslat: ★ (x)**, mert …”), alatta *Mitől változna*, *Miért nem túlzás* és *Ára*; ha két lehetőség között kicsi a különbség, *Másik álláspont*.
- **Kérdés-eszköz:** az `AskUserQuestion` kérdése magában is érthető, könnyű döntésnél három-öt, nehéznél legfeljebb nyolc mondat; az ajánlott lehetőség az első, „(ajánlott)” szóval; az indoklás a `description` mezőben áll, nem a `preview`-ban.
- **Mérce:** az ajánlott a legegyszerűbb lehetőség, amely a célnak teljesen megfelel; védelemről szóló döntésnél a tét az esély és a kár együtt, és „nagy” tétet csak akkor írsz, ha az esélyt is kimondod; új védelmet csak akkor ajánlasz, ha az esély nem elhanyagolható, a meglévő védelem nem hozza helyre a kárt, és a kár több, mint amennyibe a védelem kerül; különben új védelem nélküli lehetőséget ajánlasz, és az *Ára* sor kimondja a vállalt kockázatot.
- **Szakszó:** a valódi név marad, a bevett angol is, első előfordulásakor rövid zárójeles magyarázattal; aminek van neve, annak új magyar nevet nem alkotsz; a betűszót feloldod, a közismertet nem; a fájl-, modul- és osztálynév változatlan marad.
- **Mondat:** ige a főnévi szerkezet helyett; mondatonként egy állítás, legfeljebb két tagmondat és egy beszúrás; két közepes mondat jobb, mint öt rövid vagy egy hosszú; töltelék nincs.

A részletek az `erthetoen` skillben állnak (`~/.claude/skills/erthetoen/`): a `SKILL.md`-ben, és nehéz döntéshez, döntés-előkészítőhöz és kérdéslistához a `references/kerdes.md`-ben. Eltérésnél a skill dönt.
```
