# Never miss a day

Things that silenced my channels, and the rule each one left behind:

| What broke | Rule now |
|---|---|
| Every video failed review, the fix agent hit its usage limit, 0 posts that day | A usage limit is not a redo. If a channel has posted nothing today and the redos are used up, the best reviewed video with score ≥ 5 posts anyway (never a "wrong footage" verdict). 2nd/3rd video of the day only with score ≥ 7. |
| A footage download timed out and killed the whole make | A failed download skips to the next story instead of ending the run. |
| A render used 10 × 2.5 GB on a 16 GB server; Linux killed cron; 7 h of nothing | cron restarts itself, 8 GB swap, max 3 parallel render workers, bigger server. |
| I only noticed hours later | A check at 12:30, 18:15 and 22:30 lists every channel; anything not posted gets fixed or scheduled for its next slot. |

The cron fix:

```ini
# /etc/systemd/system/cron.service.d/override.conf
[Service]
OOMPolicy=continue
Restart=always
RestartSec=15
```
