# Pictures folder

Put image files here and the app will show them automatically. Any spot without a picture stays hidden.

```
img/
  champion/<ChampionId>.png   e.g. champion/Ahri.png, champion/MonkeyKing.png (Wukong)
  item/<itemId>.png           e.g. item/3089.png (Rabadon's Deathcap)
  rune/<slug>.png             rune name, lowercase, letters and numbers only, e.g. rune/electrocute.png, rune/legendhaste.png
  rune/tree-<slug>.png        e.g. rune/tree-domination.png
```

All of these come from Riot's Data Dragon pack for patch 16.23.1:
https://ddragon.leagueoflegends.com/cdn/dragontail-16.23.1.tgz

Inside that pack, champion squares are in `16.23.1/img/champion/` and item icons are in `16.23.1/img/item/`. Rune icons are in `img/perk-images/`; rename each one to the `<slug>.png` pattern above.
