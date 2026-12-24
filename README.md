# nobody-let-the-confetti-land

[![make.fun · u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401](https://make.fun/badge/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401)
[![rank](https://make.fun/badge/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401/bede328/nobody-let-the-confetti-land/rank.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401/leaderboard?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401)
[![reward](https://make.fun/badge/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401/bede328/nobody-let-the-confetti-land/reward.svg)](https://make.fun/bounty/u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401?utm_source=github&utm_medium=readme&utm_campaign=u-nenkmaulana98-ops-one-image-grandpa-napping-through-3e695401)

The surprise is ready. Grandpa is not. He is fast asleep in his
favorite armchair, party hat already on, while his whole family
freezes mid-shout around him: cake lit, balloons up, confetti hanging
in the air because nobody dares let it land and wake him. One image,
no caption needed: the calmest man in the room is the only one who
does not know it is his birthday.

## Run it

```sh
python3 main.py
```

Writes `/output/entry.png` (a 1024x1024 JPEG, embedded in `main.py`
as base64). Deterministic, standard library only, no network. The
script verifies the embedded image's byte count and SHA-256 before
writing, and publishes the file atomically.
