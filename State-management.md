Pre state management používame knižnicu [NgRx](https://ngrx.io/). Je to momentálne najrozšírenejšia alternatíva pre prácu s Globálnym State, inšpiráciou jej bola knižnica Redux z Reactu.

## Prečo state management a globálny state?
Silné stránky state managementu vyniknú najmä pri práci na veľkej aplikácii s komplexnou logikou na prezentačnej vrstve.
Zjednodušuje komunikáciu medzi komponentami, umožňuje záskanie kontroly nad previazanými operáciami nad UI.

Predstavme si ukážkovú hierarchiu komponentov v nákupnom košíku nejakého online obchodu:
- [app komponent]
  - [stepper krokov nákupného procesu]
  - [kontajner kroku nákupného procesu - komponent Platba a doručenie]
    - [výber spôsobu doručenia]
    - [výber spôsobu platby]
      - [informácie o platbe aj **s celkovou cenou**]
  - [bočný košík]
    - [zoznam položiek v košíku]
    - [sumár košíku aj **s celkovou cenou**]

Chceme zobraziť **celkovú cenu** aktuálne naplneného košíka na dvoch miestach na stránke. Tieto miesta sú ale v hierarchii komponentov naozaj vzdialené. V akutálnom kroku nákupného procesu sme na podstránke Platba a doručenie, tam chceme užívateľovi zobraziť celkovú uhrádzanú cenu. 
