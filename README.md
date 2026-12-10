
# mouse_log

研究室向け統合管理システム  
Laboratory Management System for Animal Research

![Version](https://img.shields.io/badge/version-3.0.6-blue)
![Python](https://img.shields.io/badge/Python-3.13-blue)
![GUI](https://img.shields.io/badge/GUI-PySide6-green)
![Database](https://img.shields.io/badge/Database-SQLite-blue)
![Platform](https://img.shields.io/badge/Platform-Windows-lightgrey)

## Overview

mouse_logは、動物実験を行う研究室において、
分散して管理されている実験関連情報を統合し、
情報の参照性、管理効率およびデータの信頼性を
向上させることを目的として開発したシステムです。

![Dashboard](screenshots/dashboard.png)

※ 架空データを用いたDEMO画面です。
在庫カードは期限切れかつ残数のあるロット数を表示しており、
登録済み在庫の総数ではありません。
実験日程の要確認表示は、未確認の予定を含む
デモデータに対する表示例です。

### Project Highlights

- 研究室内の情報管理課題を起点とした個人開発
- Python / PySide6 / SQLiteによるデスクトップアプリケーション
- 個体・実験・在庫・温湿度データの統合管理
- 個体一覧取得時の複数SQL発行を単一クエリに集約
- v3.0.6の非GUI自動テスト311件合格
- Windows実機での動作確認
- DEMO環境から実NASへの保存・ハッシュ照合確認

生成AIを実装支援に活用しながら、
要求定義、技術選定、設計判断、レビュー、
実環境での検証を担当しました。

性能改善に関する測定値、測定条件および
評価上の制約については、
[Performance Evaluation](docs/performance.md)
に記載しています。

### Technical Documentation

- [Design Decisions — 設計判断](docs/design-decisions.md)
- [Performance Evaluation — 性能評価](docs/performance.md)
- [Validation Report — 検証結果](docs/validation.md)

## Background

研究室内では、以下の情報が紙台帳、Excel、
実験ノート、外部アプリケーションなど、
異なる媒体で管理されていました。

- マウスの個体情報・飼育状況
- 体重および飼料摂取量の測定記録
- 試薬・消耗品の在庫情報
- 実験計画・実施記録
- 温湿度の測定履歴

これらの情報を横断的に参照することは容易ではなく、
情報の更新や過去の記録の確認にも課題がありました。

そこで、研究現場の要求に基づき、
情報の一元管理とデータの信頼性を重視した
ソフトウェアを設計・開発しました。

## Features

| Function | Description |
| --- | --- |
| Animal Management | 個体情報・飼育状況・所属履歴の管理 |
| Body Weight Monitoring | 個体別・群別の体重測定記録 |
| Inventory Management | 試薬・消耗品のロット単位での管理 |
| Environmental Monitoring | 温湿度データの取り込み・参照 |
| Study Management | 実験計画・群構成・実施日程の管理 |
| Data Visualization | 実験単位での測定データの集計・可視化 |
| Data Export | 実験関連データのCSV出力 |
| Backup Management | ローカル保存・NAS転送・整合性検証 |
| Update Management | プログラム更新・DBマイグレーション |

## Screenshots

以下の画像は、実運用環境から分離した
ダミーデータによるデモ環境（v3.0.6）です。

### Animal Management

個体情報、系統、性別、週齢、生存状況、
ケージおよび実験への所属を管理します。

実験への所属期間を記録することで、
過去の測定記録と実験群の対応を確認できます。

![Animal Management](screenshots/mouse-management.png)

### Animal Monitoring and Data Visualization

測定日時点の実験群への所属履歴に基づき、
群別体重を平均値 ± SDとして可視化します。

- 測定日時点の所属群に基づく集計
- 平均値および標準偏差の表示
- n = 1の場合の標準偏差帯の非表示
- 欠測日におけるグラフの分断
- 飼育記録の確認と最終的な研究解析の区別

![Group Body Weight](screenshots/body-weight.png)

個体別の時系列データも参照できます。

![Individual Body Weight](screenshots/individual-body-weight.png)

体重、飼料摂取量、温湿度、実験日程などの情報を
実験単位で参照し、CSV形式で出力できます。

### Inventory Management

試薬・消耗品をロット単位で管理し、
受入・使用・廃棄・訂正の履歴を記録します。

残数は入出庫履歴に基づいて算出し、
訂正時にも元の記録を保持する設計としています。

![Inventory Management](screenshots/inventory-management.png)

### Environmental Monitoring

SwitchBotのCSVデータを取り込み、
温湿度の測定履歴を管理します。

以下の環境指標を参照できます。

- Temperature（気温）
- Relative Humidity（相対湿度）
- Absolute Humidity（絶対湿度）
- Dew Point（露点）
- Vapor Pressure Deficit（VPD）

![Environmental Monitoring](screenshots/environment-monitoring.png)

### Backup Management

データの消失リスクを低減するため、
ローカルバックアップとNASへのバックアップ転送を実装しています。

- SQLiteデータベースのバックアップ
- ローカル保存データの検証
- NASへのバックアップ転送
- ハッシュ値による保存データの照合
- バックアップ履歴の管理
- バックアップの検証・試験復元機能

デモ環境においても、実際のNASへの保存動作を
確認しています。

なお、NASはバックアップの保存先として使用しており、
稼働中のSQLiteデータベースをNAS上で直接操作する
構成ではありません。

以下はDEMO環境におけるNASバックアップの確認画面です。

ローカル保存1件、NAS保存1件、転送待ち0件、
最新バックアップのハッシュ一致を確認しました。

![Backup Management](screenshots/backup-management.png)

## Demonstration Environment

実運用環境から分離したデモ環境を構築し、
架空の研究データを用いて動作検証を実施しました。

### Dataset

| Data | Records |
| --- | ---: |
| Studies | 3 |
| Study groups | 12 |
| Cohorts | 4 |
| Animals | 48 |
| Body weight measurements | 769 |
| Cage measurements | 384 |
| Environmental sensors | 3 |
| Environmental readings | 25,920 |
| Inventory items | 30 |
| Inventory movements | 150 |
| Study schedules | 60 |

### Database Validation

| Validation | Result |
| --- | --- |
| Application version | 3.0.6 |
| Database schema version | 12 |
| SQLite integrity check | Passed |
| Foreign key violations | 0 |
| Semantic errors | 0 |
| Missing information detected by validation | 0 |
| Overlapping assignments | 0 |

Semantic errorsは、搬入前・死亡日より後の測定記録や
日付情報の矛盾など、実装された検証条件に基づく
研究記録上の論理的な不整合を指します。

検証結果が0件であることは、
研究データの科学的妥当性そのものを保証しません。

### NAS Backup Validation

- Local backup: Completed
- NAS backup transfer: Completed
- Latest backup hash: Match confirmed
- Restore test: Not confirmed

DEMO環境では実際のNASへのバックアップ保存と、
最新バックアップのハッシュ一致を確認しました。

NASからの試験復元の成功は未確認であり、
保存成功と復旧可能性は区別しています。

### Execution and Test Environments

| Environment | Configuration |
| --- | --- |
| Application runtime | Windows / Python 3.13 |
| Automated test environment | Linux / Python 3.12.16 |
| Windows GUI validation | Manual operation |

非GUI自動テストとWindows実機での動作確認は、
異なる環境および検証範囲で実施しています。

## Technology Stack

| Category | Technology |
| --- | --- |
| Programming Language | Python |
| GUI Framework | PySide6 |
| Database | SQLite |
| Transaction Management | SQLite WAL |
| Data Exchange | CSV |
| Configuration | TOML / JSON |
| Backup Storage | Local Storage / NAS |
| Operating System | Windows |
| Testing | pytest |


## System Architecture

現行の運用構成では、アプリケーションと
SQLiteデータベースをローカルPC上で管理し、
NASをバックアップの保存先として使用しています。

```mermaid
flowchart TD
    U["User / Researcher"]

    subgraph PC["Windows / Local PC"]
        GUI["PySide6 GUI"]
        APP["Python Application"]
        FILE["CSV Import / Export"]
        REPORT["HTML Reports"]
        DB[("SQLite / WAL")]
        BACKUP["Local Backup"]

        GUI --> APP
        APP --> FILE
        APP --> REPORT
        APP <--> DB
        DB --> BACKUP
    end

    NAS[("NAS / Backup Storage")]

    U --> GUI
    BACKUP -->|"Copy and Hash Verification"| NAS
```

### Architecture Policy

- アプリケーションとDBはローカルPC上で動作
- NASはバックアップの保存先として使用
- 稼働中のSQLite DBをNAS上に配置しない
- プログラム領域とデータ領域を分離
- バックアップ転送後に保存データを照合
- 複数端末からの利用については継続検証中

## System Design

技術選定の理由、性能評価および検証結果については、
以下の文書にまとめています。

- [Design Decisions（設計判断の詳細）](docs/design-decisions.md)
- [Performance Evaluation（性能評価）](docs/performance.md)
- [Validation Report（検証結果・適用限界）](docs/validation.md)

システムの設計においては、機能の実装だけでなく、
データの整合性、保守性および運用時の安全性を重視しました。

### Data Integrity

- リレーショナルデータベースによる情報管理
- 外部キー制約による参照整合性の維持
- データベースの整合性検証
- 実験への所属期間の重複検証
- 測定記録および変更履歴の管理

### Maintainability

- プログラム領域とデータ領域の分離
- バージョン単位でのプログラム管理
- スキーママイグレーションによるDB更新
- 既存データを考慮した更新処理
- 自動テストによる変更内容の検証

### Operational Reliability

- ローカルバックアップの作成
- NASへのバックアップ転送
- ハッシュ値による保存データの照合
- バックアップの検証・試験復元
- 更新処理の異常終了を考慮した設計

### Performance

想定される研究室内のデータ規模を考慮し、
SQLクエリの最適化、インデックスの設計、
データ取得処理の改善を実施しました。

設計変更の判断にあたっては、
処理時間やSQLクエリ数などの実測値を重視しました。

## Development Approach

開発は、研究現場における課題の整理から開始しました。

1. 現行の情報管理方法と課題の整理
2. システムの要求定義
3. 技術選定とデータベース設計
4. 段階的な機能実装
5. ソースコードおよび設計内容の監査
6. 自動テスト・性能評価
7. 実環境での動作検証
8. 検証結果に基づく設計・実装の改善

実装機能を増やすこと自体を目的とせず、
研究現場での利用価値と運用上のリスクを考慮しながら、
機能の優先順位を決定しました。

## My Contribution

本プロジェクトでは、生成AIを開発支援に活用しながら、
主に以下の役割を担いました。

- 研究現場における課題の発見
- 要求定義および機能の優先順位付け
- 技術選定と設計方針の検討
- 実装内容のレビュー・監査
- データ整合性および性能の検証
- 不具合の再現・原因の切り分け
- Windows実環境への導入
- NASバックアップの動作検証
- 運用方法・更新手順の整理

生命科学研究における経験を基盤として、
研究現場の要求をソフトウェアの仕様へ落とし込み、
技術的な解決方法を検討しました。

## Project Status

研究室内の実環境における動作検証を実施しています。

Current version: 3.0.6

今後の検討事項として、以下を想定しています。

- 複数端末からの利用環境の整備
- 長期運用における安定性の検証
- ユーザーの利用状況に基づく機能改善
- データの参照性および操作性の向上

## About This Repository

本リポジトリは、mouse_logの開発背景、
設計方針、実装機能および検証結果を紹介する
ポートフォリオです。

ソースコードの配布を目的としたものではありません。

研究情報および運用環境の保護のため、
以下の情報は掲載していません。

- 実際の研究データ
- 実験動物の実際の個体情報
- 運用中のデータベース
- 認証情報
- ネットワーク情報
- NASの接続先および保存先
- 実運用環境の設定ファイル

掲載しているスクリーンショットには、
公開用に作成した架空データを使用しています。

## Author

Takeaki Ueda

Research Interests:

- Life Science
- Alzheimer's Disease Prevention
- Computational Science
- Research Software Development
- Laboratory Digital Transformation
