
# Performance Evaluation

mouse_log — 性能評価および処理効率の改善

Last updated: 2026-12-10

## 1. Objective

研究室で継続的に利用するシステムでは、
個体情報や測定記録の蓄積に伴う
処理性能の変化を考慮する必要がある。

本プロジェクトでは、処理時間だけでなく、
SQL発行数、データ取得件数、
取得結果の整合性を評価対象とした。

## 2. Estimated Data Scale

開発初期に想定したデータ規模を以下に示す。

| Data | Records |
| --- | ---: |
| Animals | 220 |
| Measurement records | 2,803 |
| Environmental sensors | 3 |
| Sampling interval | 5 min |
| Environmental readings per sensor/year | 105,120 |
| Total environmental readings/year | 315,360 |

温湿度記録は、365日間にわたり欠測なく
5分間隔で測定した場合の理論上の件数である。

## 3. SQL Query Optimization

### Problem

旧実装では、個体一覧の取得に伴い、
各個体の情報を取得するSQLが繰り返し発行されていた。

個体数の増加に伴ってSQL発行数が増加するため、
N+1クエリ問題に相当する構造が存在した。

### Improvement

個体一覧の取得処理を単一のSQL文に集約した。

改善時には、以下の情報の取得条件を維持した。

- 基準日時点での個体情報
- 週齢および週齢の推定根拠
- 生存状況
- ケージへの所属
- 実験群への所属
- 所属期間の重複検出

### Initial Benchmark

開発初期の測定記録（2026-11-13）。

| Implementation | Animals | SQL statements | Time |
| --- | ---: | ---: | ---: |
| Original implementation | 220 | 1,001 | 7.3 ms |
| Initial single-query proposal | 220 | 1 | 0.7 ms |

SQL発行数は1,001本から1本に削減された。

削減率：

(1 - 1 / 1001) × 100 = 99.90%

ただし、単一クエリの初期提案では
所属期間の重複検出が省略されていた。

したがって、7.3 msと0.7 msの比較を
同一機能の厳密な速度比較として扱わない。

旧実装のSQL発行数1,001本は、
開発初期に記録された測定値である。

当時の測定スクリプトとSQL発行数の詳細な内訳は
保存された開発記録から確認できないため、
個体数とSQL発行数の厳密な関係は確定できない。

### Revised Implementation

必要な取得条件および重複検出を維持した
修正版について、以下の測定結果を得た。

| Database condition | Animals | SQL statements | Time |
| --- | ---: | ---: | ---: |
| In-memory database | 220 | 1 | 2.66 ms |
| Disk database / WAL | 220 | 1 | 1.52 ms |
| Storage condition not recorded | 2,020 | 1 | 19.81 ms |

SQLite version: 3.53.1

これらは開発初期の測定結果であり、
v3.0.6の処理時間を示すものではない。

CPU、ストレージ仕様、反復回数および
測定値の分布については記録が十分ではない。

また、メモリDBとディスクDBの測定結果から、
一般的にディスクDBの方が高速であるとは結論しない。

## 4. Data Consistency

SQLクエリの集約によって取得結果が
変化していないことを確認した。

比較条件：

- Animals: 200
- Reference dates: 8
- Include future records: 2 conditions
- Total comparisons: 3,200 animal-condition pairs
- Detected mismatches: 0

比較対象には週齢、推定フラグ、理由文、
生存状況、ケージおよび群への所属を含む。

この結果は、測定した条件における
新旧処理の一致を示すものであり、
すべての入力条件での同一性を保証するものではない。

この整合性比較は200個体を対象とした評価であり、
220個体を対象とする性能測定とは異なる検証条件である。

性能測定と整合性比較の対象数は統一していない。

## 5. Environmental Data Retrieval

温湿度データについて、
取得件数とSQL処理時間の関係を評価した。

| Retrieval condition | Returned records per sensor | Time |
| --- | ---: | ---: |
| One year / raw readings | 105,120 | 67.9 ms |
| One year / daily aggregation | 365 | 51.3 ms |
| One month / hourly aggregation | 744 | 3.5 ms |

これらは開発初期の測定記録である。

1年間のデータを日単位で集約した場合、
取得件数は105,120件から365件へ減少した。

取得件数の削減率は99.65%である。

一方、測定されたSQL処理時間は
67.9 msから51.3 msへの変化であり、
取得件数と処理時間は比例していない。

また、これらの測定値はGUIの描画時間や
アプリケーション全体の応答時間を示していない。

集約処理を採用する場合には、
欠測、集約期間、タイムゾーン、
平均値および最小・最大値の扱いを
明確にする必要がある。

## 6. Index Design

個体の表示番号による検索について、
検索条件に対応するインデックスを追加した。

SQLiteのクエリプランにより、
対象のインデックスが利用されることを確認した。

ただし、インデックス追加による
GUI全体の応答時間の改善は測定していない。

## 7. Interpretation and Limitations

性能評価では、以下を区別する。

- SQL発行数
- SQL実行時間
- データ取得件数
- GUI描画時間
- アプリケーション全体の応答時間
- 利用者の実際の作業時間

本資料の測定値は、開発初期における
設計変更の判断材料として使用したものである。

最新版であるv3.0.6の総合的な性能や、
長期運用時の応答性能を保証するものではない。

## 8. Future Evaluation

今後の性能評価では、以下を検討する。

- 測定スクリプトと実行環境の記録
- 同一条件での複数回測定
- 中央値および測定値の分布
- GUIを含めた応答時間の評価
- データ量の増加に伴う性能変化
- 複数利用者による同時更新時の挙動

## References

[1] Internal development record,
"Architecture Decisions and Performance Measurements,"
2026-11-13.

[2] SQLite, "Query Planning."
https://www.sqlite.org/queryplanner.html

[3] SQLite, "Write-Ahead Logging."
https://www.sqlite.org/wal.html

---

[Back to README](../README.md)
