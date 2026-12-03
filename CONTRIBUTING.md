# Pravidla práce v repozitáři

## Pojmenování souborů

`<TYP>-<číslo>-<blok-nebo-téma>.<přípona>` – malá písmena, bez diakritiky, slova oddělená pomlčkou.

| Typ | Příklad |
|---|---|
| UC diagram | `UC-01-pacientska-aplikace.drawio` |
| Stavový diagram | `SD-03-zivotni-cyklus-mereni.drawio` |
| Component diagram | `CMP-01-system.drawio` |
| ER diagram | `DB-01-er-diagram.drawio` |
| Mockup | `GUI-04-portal-detail-pacienta.png` |

Číslování UC: 01 pacientská aplikace (R1), 02 webový portál (R1), 03 WEB API (R2), 04 integrátor pro NIS (R3).
Číslování stavových diagramů: 01 klinický stav, 02 dotazník (R1), 03 životní cyklus měření, 04 alert (R2), 05 synchronizace pacienta, 06 spojení s NIS (R3).

## Větve a commity

- `main` je vždy odevzdatelná verze; přímo do ní se necommituje.
- Každý pracuje ve větvi `kaja/...`, `vojta/...`, `market/...` (např. `r3/pozadavky-integrator`).

## Před koncem každé fáze

1. Vlastní výstupy jsou v `main` přes schválený merge request.
2. Exporty diagramů jsou aktuální.
3. Projitý „Kontrolní checklist povinných minim“ z plánu projektu.
