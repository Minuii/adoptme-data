# adoptme-data

Data only, saved every 15 minutes by the bot of [adoptme-ml](https://github.com/Minuii/adoptme-ml) (the code, the website and everything else live there).

- `ads/<site>/<day>/`: trade offers from amvgg and Elvebredd, one small file per bot run (`backfill/`: older offers)
- `trades/<day>.jsonl`: completed amvgg trades

What the fields mean and how the files are read: `scraper.py` in adoptme-ml.
