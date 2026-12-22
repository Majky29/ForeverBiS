# ForeverBiS

Addon pre WoW Forever s Phase 1 BiS listami pre všetky classy. V tooltipe itemu ukáže, pre ktoré specy je BiS, a príkazom `/bis` otvorí okno s celými listami vrátane zdroja každého itemu.

**[BiS list v Google Sheets](https://docs.google.com/spreadsheets/d/11ixCBdH7LQDqAwjfB4Efm8ceCzyLgBdxgOmwimnd7aI/edit)** je tabuľka, z ktorej addon vychádza.

## Inštalácia cez WowUp

Vo WowUp otvor **Get Addons → Install from URL** a vlož:

```
https://github.com/Majky29/ForeverBiS
```

Ručná inštalácia: stiahni zip z [Releases](https://github.com/Majky29/ForeverBiS/releases) a rozbaľ priečinok `ForeverBiS` do `Interface/AddOns`.

## Vydanie novej verzie

1. Zvýš verziu v `ForeverBiS/ForeverBiS.toc` aj v `ForeverBiS/Core.lua` (`ns.VERSION`).
2. Vytvor release s tagom verzie (napr. `1.2.5`) a prilož zip `ForeverBiS-<verzia>-forever.zip`, v ktorom je priečinok `ForeverBiS/`.

Názov zipu musí končiť na `-forever`, podľa toho WowUp spozná verziu hry.
