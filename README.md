Készíts egy egyszerű „félkarú rabló” játékot C# és WPF technológiával, amelyben a felhasználó egy gomb megnyomásával elindítja a pörgetést, és a program véletlenszerű eredményt generál.

Követelmények

Felhasználói felület:
3 db tárcsa, amelyeken a szimbólumok találhatók (mindegyiken 3 szimbólum látható egymás alatt, a középső sorban vizsgáljuk a szimbólumok egyezőségét)
Pörgetés gomb
egyenleg kijelző
eredmény üzenet (Win / Lose)
Játékmenet logika:
A játék induló egyenlege pl. 100 kredit
Egy pörgetés költsége pl. 10 kredit
A gomb megnyomásakor a program ellenőrizze, van-e elegendő kredit
A program véletlenszerűen forgassa meg a tárcsákat külön-külön
Ha mindhárom tárcsa forgása megállt, a középső sor legyen ellenőrizve
Nyeremények:
3 egyforma esetén nagyobb nyeremény, pl. 50 kredit
2 egyforma esetén kisebb nyeremény, pl. 20 kredit
A pörgetés animálva legyen, ne csak megjelenjenek a szimbólumok, hanem forogjanak a tárcsák.
Keress képeket (pl. gyümölcsök) és használd őket, mint szimbólumok.

A klasszikus mechanikus gépeken egy tárcsán 10-20 szimbólum is lehet, a programot is ilyen módon kellene megvalósítani. Viszont bemutatáskor ebben az esetben előfordulhat, hogy nagyon sokat kellene pörgetni, hogy a nyerést teszteljük. A programot úgy kell elkészíteni, hogy a kódban(!) egyetlen érték módosításával lehessen csökkenteni a tárcsán lévő szimbólumok számát (pl. teszteléskor csak 4 szimbólum, hamarabb lehet nyerni).

A projektet a határidő utáni órán röviden be kell mutatni és 1-2 kérdést teszünk fel. A jegy 100%-os jegy.

Plusz funkciókért kisötöst adunk, pl.
nyerési statisztika
választható kredit -> a nyeremény arányosan nő
nem csak egyező szimbólumokkal, hanem pl. egy adott sorozattal is lehet nyerni
hangok pörgetéshez, nyerések esetében
stb.

