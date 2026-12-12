# ac-note-traffic

Live-traffic snapshots for the **AIRLINE SAGA ATC** game on [ac-note](https://www.ac-note.com/).

- Every 15 minutes a GitHub Actions job fetches aircraft around Tokyo Haneda (RJTT), Seoul Incheon (RKSI), Busan Gimhae (RKPK), Sapporo New Chitose (RJCC) and Fukuoka (RJFF) from [adsb.lol](https://adsb.lol/) and overwrites the `traffic-data` branch with small JSON files (`rjtt.json`, `rksi.json`, plus morning / noon / evening records such as `rjtt_am.json`).
- The branch is force-pushed as a single commit, so no history piles up.

## Data licence

The traffic data comes from adsb.lol and is made available under the [Open Database License (ODbL) 1.0](https://opendatacommons.org/licenses/odbl/1-0/). The files on the `traffic-data` branch are a derived database and are shared under the same licence.

## 한국어 · 日本語

- 관제편 「실제 교통 근무」용 자료입니다. 15분마다 adsb.lol(ODbL 1.0)에서 하네다 · 인천 · 김해 · 신치토세 · 후쿠오카 둘레 항공기를 받아 `traffic-data` 가지에 덮어씁니다.
- 管制編「実際の交通で勤務」用のデータです。15分ごとに adsb.lol（ODbL 1.0）から羽田・仁川・金海・新千歳・福岡周辺の航空機を受け取り、`traffic-data` ブランチを上書きします。
