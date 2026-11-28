# FPL Helper

Small Gradio app that looks at your Fantasy Premier League squad and suggests a captain, using public FPL data.
تطبيق صغير بـ Gradio بيحلل تشكيلتك في فانتازي الدوري الإنجليزي ويقترح كابتن، من بيانات FPL العامة.

## What it does / بيعمل إيه
- Loads your current-gameweek squad from your public Team ID (no email or password).
- Scores players: form + expected points + ease of next 3 fixtures, reduced if injured or doubtful.
- Suggests a captain and one swap idea per position (within your bank).
- Shows a simple pitch. You can pick another captain; this is **display only**.

## Install and run / التثبيت والتشغيل
```
pip install -r requirements.txt
python app.py
```
Open the local link it prints (usually http://127.0.0.1:7860).

## Find your IDs / إزاي تجيب الأرقام
- **Team ID**: open your Points page on the FPL website; the number in the URL `.../entry/NUMBER/event/N` is your Team ID.
- **League ID**: open a mini-league page; the number in `.../leagues/NUMBER/standings/c` is the League ID.
- Name lookup: leave Team ID empty, enter League ID + exact team (or manager) name. It scans only the first 2000 teams of the league. If the name is duplicated, use the Team ID.

## Caveats / تنبيهات
- The score is a simple formula, not a guarantee.
- Swap ideas ignore the 3-players-per-club rule and real selling prices.
- The captain choice does not change anything on the FPL site.
- Not affiliated with or endorsed by the Premier League or FPL. Uses undocumented public endpoints that may change or rate-limit.
