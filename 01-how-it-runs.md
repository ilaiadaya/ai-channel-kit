# How it runs

Every channel has 3 jobs a day: **make** (night or morning), **review + post** (at fixed slot times), **numbers** (night).

```
02:30-07:30  make     an agent writes today's script from the channel brief, makes the video, writes meta.json
12:00-23:00  post     at each slot: pick the oldest ready video → review gate → post (or redo, see 04)
23:40        numbers  views/subs per channel → tomorrow's agent reads what won
```

One crontab, one line per job (example):

```cron
30 5  * * *  run.sh my-channel                 # make video 1
0  11 * * *  run.sh my-channel --suffix b      # make video 2
0  15 * * *  run.sh my-channel --suffix c      # make video 3
10 15,18,21 * * *  post-ready.sh my-channel    # 3 slots a day
```

Rules that matter:
- Post at the same slot times every day. A video that misses its slot waits for the next slot, never a random hour.
- Every make writes `meta.json` (title, description, tags, status `ready`). Posting is a separate job, so a broken make never posts.
- The agent never posts, never deletes a posted video, never touches another channel.
