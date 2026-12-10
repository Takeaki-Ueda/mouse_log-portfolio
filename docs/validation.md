
# Validation Report

mouse_log — 検証結果および適用限界

- Application version: 3.0.6
- Last updated: 2026-12-10

## 1. Validation Policy

本プロジェクトでは、機能の実装と
実運用への適用可否を区別する。

以下の検証を個別に扱う。

- Automated tests
- Database integrity validation
- Windows GUI validation
- NAS backup validation
- Multi-client validation
- Operational acceptance

一つの検証結果をもって、
システム全体の安全性を保証するものではない。

## 2. Automated Tests

### Environment

| Item | Condition |
| --- | --- |
| Date | 2026-12-09 |
| Application version | 3.0.6 |
| Operating system | Linux |
| Python | 3.12.16 |
| Test scope | Non-GUI |
| Test suites | 26 |
| Passed tests | 311 |

### Test Results

| Test suite | Passed |
| --- | ---: |
| test_activation.py | 14 |
| test_animals.py | 19 |
| test_backup_present.py | 7 |
| test_dashboard_present.py | 6 |
| test_desktop_launch.py | 13 |
| test_desktop_text.py | 11 |
| test_environment.py | 13 |
| test_host_api.py | 19 |
| test_inventory.py | 7 |
| test_inventory_corrections.py | 7 |
| test_layout.py | 35 |
| test_local_authenticated.py | 5 |
| test_managed_backup.py | 10 |
| test_regression_002.py | 11 |
| test_regression_003.py | 13 |
| test_regression_004.py | 4 |
| test_stage1.py | 16 |
| test_stage2.py | 18 |
| test_theme.py | 23 |
| test_ui_icons.py | 2 |
| test_v214.py | 13 |
| test_v215.py | 9 |
| test_v217.py | 8 |
| test_v304.py | 10 |
| test_v305.py | 11 |
| test_v306.py | 7 |
| Total | 311 |

### Limitations

上記は非GUIテストの結果である。

PySide6を使用する以下のテストについては、
当該Linux環境では実行していない。

- test_desktop.py
- test_local_desktop.py

NAS関連の自動テストでは、
ローカルの一時フォルダを使用している。

実際のNASへのSMB通信、
ネットワーク障害時の挙動およびアクセス権限は、
これらの自動テストのみでは検証できない。

## 3. Database Validation

### Demonstration Environment

2026-12-10にWindows実機上で、
実運用環境から分離したDEMO環境を構築した。

架空のデータを使用し、
DBの生成およびスキーママイグレーションを実施した。

| Data | Records |
| --- | ---: |
| Studies | 3 |
| Study groups | 12 |
| Cohorts | 4 |
| Animals | 48 |
| Measurements | 769 |
| Cage measurements | 384 |
| Environmental sensors | 3 |
| Environmental imports | 3 |
| Environmental readings | 25,920 |
| Inventory items | 30 |
| Inventory movements | 150 |
| Study schedules | 60 |

### Migration

スキーマ版10のDEMOデータベースに対して、
以下のマイグレーションを適用した。

- Version 11
- Version 12

### Results

| Validation | Result |
| --- | --- |
| Database schema version | 12 |
| SQLite integrity_check | ok |
| Foreign key violations | 0 |
| Semantic errors | 0 |
| Missing information detected by validation | 0 |
| Overlapping assignments | 0 |
| Out-of-range measurements detected | 0 |

Database validation: Passed

本検証結果は、使用したDEMOデータと
定義済みの検証条件に基づく。

検証項目に含まれない情報の欠落や
入力内容の誤りまで否定するものではない。

### Semantic Validation

SQLiteの構造的整合性および外部キー整合性とは別に、
研究記録における論理的な矛盾を検証する。

| Severity | Validation target |
| --- | --- |
| Error | 将来日付の生死記録 |
| Error | 搬入前の生死記録 |
| Error | 出生日と搬入日の矛盾 |
| Error | 死亡日より後の測定記録 |
| Error | 搬入前の測定記録 |
| Error | 搬入前から始まるケージ所属記録 |
| Info | 週齢の算出根拠の欠落 |
| Info | 訂正された妥当範囲外の測定値の追跡 |

この検証は、実装された条件に基づく
記録上の矛盾および情報の欠落の検出を目的とする。

研究データの真実性や実験方法の科学的妥当性を
保証するものではない。

Implementation references (internal):

- src/db.py: check_integrity()
- src/queries.py: semantic_anomalies()
- schema/003_correction_and_calendar.sql: v_semantic_anomaly

## 4. Windows GUI Validation

Windows実機上のv3.0.6で、
DEMO環境を使用した画面表示と操作を確認した。

確認対象：

- Dashboard
- Animal management
- Inventory management
- Environmental monitoring
- Study registration interface
- Group-level body weight visualization
- Individual-level body weight visualization
- Backup management

![Dashboard](../screenshots/dashboard.png)

この確認は手動による動作確認であり、
すべてのGUI操作経路を網羅した
自動テストの合格を意味しない。

## 5. NAS Backup Validation

### Date

2026-12-10

### Environment

Windows実機上に構築した独立DEMO環境を使用した。

- Synthetic research data
- Independent configuration
- Local SQLite database
- Dedicated NAS backup destination

### Observed Results

| Validation | Result |
| --- | --- |
| Local backup | Completed |
| NAS backup transfer | Completed |
| Local backups displayed | 1 |
| NAS saved backups displayed | 1 |
| Pending backups displayed | 0 |
| Latest backup hash | Match confirmed |
| Backup size displayed | 5.81 MB |

バックアップ管理画面において、
最新バックアップのNAS保存および
ハッシュ一致が確認済みであることを確認した。

![NAS Backup Validation](../screenshots/backup-management.png)

なお、これは画面に記録された照合結果に基づく確認である。
試験復元そのものの成功については別途検証を要する。

NASを稼働中のDBの保存場所として
使用しているわけではない。

### Limitations

今回のDEMO環境での確認範囲は、
NASバックアップの保存動作である。

以下については別途検証が必要となる。

- 認証付き本番運用と同一条件での受入試験
- NASアクセス権限の体系的な検証
- ネットワーク障害時の動作
- 長期運用時のバックアップ管理
- NASバックアップからの試験復元結果
- 実データを対象とした復旧手順

バックアップの保存成功と、
障害発生後の復旧成功は区別する。

## 6. Multi-client Validation

3.0系では、複数端末からの利用を想定した
ホストAPI、認証、権限管理および
通信経路の保護機構を開発した。

実端末間での導入試行も行ったが、
クライアント側の実行環境および
運用上の課題が確認された。

そのため、複数端末からの利用を保留し、
ローカル運用を維持している。

現行版の検証結果は、
複数PC間での安定した同時利用が
成立していることを示すものではない。

## 7. Current Validation Status

| Validation area | Status |
| --- | --- |
| Non-GUI automated tests | 311 passed |
| Database migration | Passed in DEMO |
| Database integrity | Passed in DEMO |
| Windows GUI | Manual operation confirmed |
| NAS backup transfer | Confirmed in DEMO |
| Full GUI automated testing | Not established |
| NAS recovery testing | Not confirmed |
| Multi-client deployment | Deferred |
| Concurrent multi-user operation | Not established |
| Long-term operational stability | Further evaluation required |

## 8. Conclusion

検証した条件において、
mouse_logの主要な管理機能、
データベースの整合性および
NASへのバックアップ保存を確認した。

一方、未検証事項を明確に区別し、
実装された機能を無条件に
実運用へ展開しない方針としている。

## References

[1] Internal development record,
"mouse_log 3.0.6 Validation Report,"
2026-12-09.

[2] Internal development record,
"mouse_log 3.0.6 Distribution and Acceptance,"
2026-12-09.

[3] Windows DEMO execution log and screenshots,
2026-12-10.

---

[Back to README](../README.md)
