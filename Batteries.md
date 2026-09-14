![Batteries](https://raw.githubusercontent.com/turret001/OffGrid/main/images/04-batteries.png)

Batteries keep the house running at night. Draining them past their **damage floor** wears them out for good, so the
controller protects them.

## The floor and the way back

| Rack | Floor | Power back on, at least at |
| --- | --- | --- |
| Improvised Battery Crate | 30% | 35% |
| Battery Bank | 15% | 25% |
| Sealed Battery Cabinet | 8% | 25% |

## What happens at night

1. The batteries run the house until they reach the **floor**.
2. The controller **cuts the house off** that same minute. The screen says `LOW BATT` and `LOAD SHED BACK AT N%`.
   Batteries sitting at the floor do not wear.
3. When the sun is back, the batteries charge. Power returns **by itself** once they can run what is switched on for
   about half an in-game hour: never below the minimum above, at most 95%.
4. **Switching appliances off** while the house is dark lowers N, so power comes back sooner.

## Grades at a glance

| | Improvised crate | Battery Bank | Sealed cabinet |
| --- | --- | --- | --- |
| Damage floor | 30% | 15% | 8% |
| Wear per hour below the floor | 2.2% | 1.0% | 0.35% |
| Round trip (energy kept) | 72% | 86% | 94% |
| Capacity left at -10 C | 42% | 55% | 74% |
| Can be equalised | yes | yes | no |

## Equalise

A worn bank that is **full**, with **spare sun**, gets back about **2% health per hour**. Right-click the controller,
**Off-Grid › Start an equalisation charge**. It stops by itself when recovered. The option only shows when a crate or
Battery Bank has health to recover.

## Cold

A cold bank takes less charge. Its Info card shows an amber *Takes charge up to* line. In winter, the same batteries
carry you for fewer hours.

## Breaker trip

Old versions latched off when the bank ran flat. If a controller still says **BREAKER TRIP**, use **Off-Grid › Reset
the breaker** once.

[Back to the guide list](Home)
