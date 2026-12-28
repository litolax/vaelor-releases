# Bounce Parkour

Мод Vaelor 0.2.0 (данные, без кода): батуты, скользкие и быстрые поверхности, лиана-лестница.

## Таблица блоков

| Блок | id | bounce | grip | speed | Высота отскока (модель) |
|---|---|---|---|---|---|
| Мягкий батут / Soft Bounce Pad | `bounce_soft` | 8 | — | — | 1.2 блока |
| Малый батут / Small Bounce Pad | `bounce_small` | 14 | — | — | 3.8 блока |
| Батут / Bounce Pad | `bounce_pad` | 20 | — | — | 7.7 блока |
| Сильный батут / Strong Bounce Pad | `bounce_strong` | 28 | — | — | 15.1 блока |
| Большой батут / Big Bounce Pad | `bounce_big` | 36 | — | — | 24.9 блока |
| Мега-батут / Mega Bounce Pad | `bounce_mega` | 48 | — | — | 44.3 блока |
| Скользкий лёд / Slick Ice | `slick_ice` | — | 0.10 | 1.2 | — |
| Слизь-камень / Slime Stone | `slick_slime` | — | 0.25 | 1.0 | — |
| Мокрый камень / Wet Stone | `slick_wet_stone` | — | 0.30 | 1.0 | — |
| Дорожка ускорения / Speed Track | `speed_track` | — | 1.0 | 2.0 | — |
| Плита ускорения / Speed Plate | `speed_plate` | — | 1.0 | 3.5 | — |
| Лиана-лестница / Vine Ladder | `vine_ladder` | — | — | — | — |

## Формула

Высота отскока (модель, гравитация ядра 26): `h = bounce² / (2·26)`.

## Текстуры

Свои PNG 16×16 (`textures/block/`), у каждого блока свои грани:

- **батуты** — деревянная рама, цветной мат (6 цветов от зелёного к фиолетовому) и тёмная/белая стрелка вверх на верхней грани, пружины на боку, общий деревянный низ `pad_bottom.png`;
- **скользкие** — `slick_ice.png` (голубой лёд с бликами), `slick_slime.png` (зелёная слизь с пузырями), `slick_wet_stone.png` (тёмный камень с потёками воды);
- **быстрые** — `speed_track_*` (тёмная дорожка с жёлтыми шевронами вперёд), `speed_plate_*` (металлическая плита с заклёпками и оранжевыми шевронами);
- **лиана-лестница** — своя модель `models/block/vine_ladder.json` (форма лестницы ядра) и своя текстура `vine_ladder.png`: вьющиеся зелёные стебли-лианы с листьями, перекладины — тонкие изогнутые плети, а не сплошные доски (между ними прозрачные просветы).

## Ограничения

- bounce ≤ 48 (путь до `max_y = 384` и зона смещения тела);
- свой `player.toml` и `[provides] player` намеренно не добавлены — правила `[bounce]` (`min_fall_speed = 2.5`, `jump_factor = 1.2`) остаются в `core`;
- условия «прыжок выше N блоков» в движке нет — достижения только `place` и `have`;
- лиана-лестница использует модель `core:block/ladder`.

## Как проверить

```powershell
& "$env:APPDATA\Vaelor\launcher\versions\0.2.0\vaelor.exe" --mods mods --data data --temporary --lang ru `
  --command "/give bounce_parkour:bounce_pad 10" --screenshot data/shot.png --screenshot-after-secs 20
Get-Content data\logs\vaelor.log -Encoding UTF8 | Select-String 'integrated server started|ERROR'
```

Успех: `integrated server started ... mods={"core", "bounce_parkour"}` и нет строк `ERROR`.

## Результаты проверки в игре

Запуск 26.12.2026 (Vaelor 0.1.0, временный мир, `--lang ru`):

```
integrated server started seed=1592594266 world=Temporary { seed: 1592594266 } mods={"bounce_parkour", "core", "more_tnt"}
```

Строк `ERROR` в логе — 0. Команда `/give bounce_parkour:bounce_pad 10` отработала (`items given by command ... id=bounce_parkour:bounce_pad count=10`), блок ставится, текстуры загружаются.

Замер `bounce_pad` (bounce 20): подскок с верха батута (Y = 9.0) — по F3 `XYZ` высшая точка глаз 18.2, т.е. ноги 16.58 → высота отскока ≈ 7.6 блока против модели 7.7 (−1.6%, в допуске ±10%). Достижение `bounce_parkour:parkour/first_bounce` выдано в логе (`an achievement ... id=bounce_parkour:parkour/first_bounce`).

Пользователь проверил в игре 26.12.2026: постановка, отскок, скольжение на `slick_ice`, ускорение на `speed_track`, лазание по `vine_ladder` — всё работает.

27.12.2026 мод обновлён под Vaelor 0.2.0: поля блоков (`bounce`, `grip`, `speed`, `climbable`, `orientation`, `needs_support`), модель лианы и достижения не менялись; пробный запуск 0.2.0 с модами `more_tnt` и `more_animals` прошёл без `ERROR`.
