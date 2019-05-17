Pre state management používame knižnicu [NgRx](https://ngrx.io/). Je to momentálne najrozšírenejšia alternatíva pre prácu s Globálnym State, inšpiráciou jej bola knižnica Redux z Reactu.

## Prečo state management a globálny state?
Silné stránky state managementu vyniknú najmä pri práci na veľkej aplikácii s komplexnou logikou na prezentačnej vrstve.
Zjednodušuje komunikáciu medzi komponentami, umožňuje záskanie kontroly nad previazanými operáciami nad UI.

Predstavme si ukážkovú hierarchiu komponentov v nákupnom košíku nejakého online obchodu. Máme položky v košíku, aktuálne máme pred sebou zobrazený 3. zo 4 krokov nákupného procesu. Stránka od nás chce výber jednej z možností platby, v bočnom paneli stránky zároveň vidíme aktuálny obsah košíka so sumarizáciou. 
Komponenty sú teda napr. v takejto hierarchii:

- <app komponent>
  - <stepper krokov nákupného procesu>
  - <kontajner kroku nákupného procesu - aktuálne komponent Platba a doručenie>
    - <výber spôsobu doručenia>
    - <výber spôsobu platby>
      - <informácie o platbe aj **s celkovou cenou**>
  - <bočný košík>
    - <zoznam položiek v košíku>
    - <sumár košíka aj **s celkovou cenou**>

Chceme zobraziť **celkovú cenu** aktuálne naplneného košíka na dvoch miestach na stránke. Tieto miesta sú ale v hierarchii komponentov naozaj vzdialené. V akutálnom kroku nákupného procesu sme na podstránke Platba a doručenie, tam chceme užívateľovi zobraziť celkovú uhrádzanú cenu. Celkovú cenu tiež zobrazujeme v bočnom košíku, ktorý užívateľ vidí počas všetkých krokov nákupného procesu.

Aké sú možnosti?
- vypýtame si obsah košíka aj s celkovou cenou v oboch komponentoch ([informácie o platbe] aj [sumár košíku]) nezávisle. Toto je neefektívne riešenie, lebo zbytočne robíme dva rovnaké requesty na backend.
- obsah košíka s celkovou cenou získame jediným requestom v najbližšom spoločnom predkovi - [app komponent] a pomocou @Input parametrov dostaneme túto informáciu na obe miesta. Toto riešenie má nevýhodu v tom, že kvôli prenosu informácií medzi vzdialenými komponentami máme @Input parametre aj na komponentoch, kde nie sú potrebné.
- aktuálny obsah košíka môžeme udržiavať globálne v servise a komponenty môžu k nemu pristupovať injektovaním tohto servisu. Jedná sa ale o globálne dostupné dáta, je dôležité nastaviť pravidlá pre prístup na ne, pre ich zmeny a oznamovanie zmien naprieč aplikáciou. Je to jedno z lepších riešení, ale má svoje úskalia... Voľne prístupný globálny stav je nebezpečným zdrojom problémov a neočakávaných chýb ktoré sa ťažko dohľadávanú a opakovane vyvolávajú.

## Riešenie pomocou NgRx
Môžeme využiť State Kontajner NgRx, ktorý rieši State Management. Informácie ktoré chceme uchovávať a zdieľať naprieč komponentmi v aplikácii **umiestnime** do State kontajnera. 
* Ktorýkoľvek komponent z aplikácie sa môže prihlásiť na odber údajov o stave, je informovaný o jeho zmenách
* Zmeny tohto globálneho stavu nie je možné vykonávať priamo. Pre vykonanie zmeny stavu je potrebné vyvolať **Akciu**. Vďaka tomu sú všetky zmeny globálneho stavu pod kontrolou, vieme prečo sa konkrétna hodnota zmenila a kto túto zmenu inicioval.

