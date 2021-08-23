## Algoritmus
Na začiatku program prejde všetky existujúce fakty pre všetky pravidla a nájde pre každú ich podmienku fakty, ktoré majú vhodne znalosti, to znamená oni spĺňajú vzory podmienok. Ďalej on prejde každé pravidlo osobitne a vyberie z vhodných faktov, také dvojice alebo trojice, ktoré sú tvoria splnenú podmienku a zapíše výsledok, teda pridá akciu do zoznamu možno spustiteľných.
Potom všetky akcie budú odfiltrovane: budú vymazane zo zoznamu tie, ktoré pridávajú fakt, ktorý už je alebo ruší fakt, ktorý tam nie je.
Z tých akcií, čo pozostalý systém vyberie prvý a vykoná ho. Po vykonanej jednej akcie, pravidla budú obrobené nanovo.
Samostatne pravidlo je obrobené tak, že dostávame zoznam všetkých podmienok, ktoré majú byt splnené, systém vymaže všetky podreťazce obsahujúce ‘?‘. Ďalej v faktoch, ktoré on dostal vyhľadá vyskytnutie všetkých ostatných podreťazcov. A tie fakty, ktoré prešli tuto podmienku zostávajú. Už medzi nimi systém porovná dáta na miestach, kde sa vyskytujú ‘?‘. Ak aj tieto podmienky sú splnené, systém tvorí výsledné akcii z dát týchto faktov.
## Program
Hlavná časť programu je napísaná ako GUI pomocou pyqt5 tool v Pythone.
Systém vie načítať fakty a pravidla so súboru. Teraz sú nachystané dve bazy znalosti: Rodinne vzťahy a mnou vytvorená Work.
Systém môže ukázať vykonanie po jednému kroku alebo zbehnúť všetky možne akcie do konca. On zobrazí zoznam faktov, ktoré teraz sú aktuálne v systéme, zoznam všetkých pravidiel, akcii, ktoré budú vykonávané v nástupných krokoch a sú vypočítané z aktuálnych faktov a zoznam vypísaných sprav.
Je možnosť pre používateľa pridať fakt v tom okamihu, v ktorom systém je teraz. Po pridaní faktu, všetky akcii budú vypočítané nanovo. Fakt, ktorý už je v systéme nebude pridaný do zoznamu.