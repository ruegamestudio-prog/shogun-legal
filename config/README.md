# Shadow of the Shogun remote config

`remote-v1.json` is read by the game at start (format 1). A new file is applied the next time the menu opens,
never in the middle of a night. Values outside the allowed range are clamped; unknown keys are ignored. With no
file, no connection or a broken file the game uses its built-in values.

| key | range | effect |
|---|---|---|
| enemy_health_mult | 0.5 – 2 | health of normal enemies and elites |
| enemy_damage_mult | 0.5 – 2 | damage of normal enemies and elites |
| spawn_interval_mult | 0.5 – 2 | time between spawns (higher = fewer enemies) |
| boss_health_mult | 0.5 – 2 | boss health |
| boss_damage_mult | 0.5 – 2 | boss damage |
| quest_reward_mult | 0.5 – 3 | gold from daily and weekly quests |
| blessing_weight.&lt;id&gt; | 0 – 5 | how often a card is offered (0 = never), e.g. `blessing_weight.foxfire` |
| ads_interstitial_first_after_runs | 0 – 20 | nights before the first interstitial (when ads exist) |
| ads_interstitial_min_runs | 1 – 20 | nights between interstitials |
| ads_interstitial_min_seconds | 60 – 3600 | seconds between interstitials |
| ads_daily_chests | 0 – 5 | ad chests per day |
| ads_revives_per_night | 0 – 1 | ad revives per night |

Values are strings with a dot decimal separator. Check the JSON before pushing (a broken file is ignored, so the
game keeps the last good values it cached).
