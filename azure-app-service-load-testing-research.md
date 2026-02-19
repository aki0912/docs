# Azure App Service における負荷テスト調査結果

作成日: 2026-02-19

## 1. まず結論
- Azure App Service の負荷テストは、基本は **Azure Load Testing** を使うのが公式推奨です。
- 画面操作だけで実施するなら **URL ベースのクイックテスト** が最短です。
- 認証・複数エンドポイント・非 HTTP 処理・高度なシナリオが必要なら **JMeter/Locust スクリプト**を使います。
- 本番想定テストでは、
  - サービス連携（DBや API）も含むサーバー側メトリクス取得
  - スケール設定・失敗判定・回帰比較
  - CI/CD 統合（失敗時の品質ゲート）
  を必ず一緒に設計します。

## 2. 公式情報ソース（重要点）
- Azure App Service 向け負荷テスト導線
  - App Service から直接 URL ベース or スクリプトでテスト作成可。
  - スロット（デプロイ先）を指定可能。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/how-to-create-load-test-app-service
- Azure Load Testing の概要（App Service との連携）
  - URL ベース / JMeter / Locust、サーバー側/クライアント側メトリクス、失敗基準、CI/CD 統合などを説明。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/concept-load-test-app-service
- 事前準備（Azure Load Testing リソース作成）
  - クイックスタートでリソース作成、テスト作成、実行手順。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/quickstart-create-and-run-load-test
- サーバー側メトリクス監視
  - テストに App コンポーネントを追加し、関連メトリクスを取得。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/how-to-monitor-server-side-metrics
- 失敗基準・Auto stop
  - 50 条件まで、集計方法と閾値、個別リクエスト指定、CI/CD の YAML での定義。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/how-to-define-test-criteria
- テスト結果比較/回帰確認
  - 最大 10 件比較、ベースライン比較、トレンド表示（リクエスト、応答時間、エラー率など）。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/how-to-compare-multiple-test-runs
- private endpoint / 制約ネットワークの負荷テスト
  - VNet 注入、NSG、アウトバウンドルール、IP 空間・IPv6 制約。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/how-to-test-private-endpoint
- App Service スケール
  - オートスケール（CPU/メモリ/キュー長）と自動スケーリング（HTTP トラフィックベース）の違い。
  - 詳細: https://learn.microsoft.com/azure/app-service/manage-automatic-scaling
  - 補助: https://learn.microsoft.com/azure/azure-monitor/autoscale/autoscale-overview
- アクセス制限との共存
  - IP 制限/サービスタグ、サービスエンドポイントルール、暗黙拒否を理解。
  - 詳細: https://learn.microsoft.com/azure/app-service/app-service-ip-restrictions
- Application Insights メトリクス
  - request_time / requests/sec / queue などを評価指標に活用。
  - 詳細: https://learn.microsoft.com/azure/azure-monitor/app/metrics-overview
- CI/CD 統合（Azure Pipelines/GitHub Actions）
  - 既存テストの自動実行、結果をログ/アーティファクトで出力。
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/quickstart-add-load-test-cicd
  - 詳細: https://learn.microsoft.com/azure/app-testing/load-testing/how-to-configure-load-test-cicd

## 3. 実施手順（実運用でそのまま使える流れ）
1. **事前準備**
   - App Service が稼働していること。
   - App Service のリソースと Load Testing リソース作成権限（Contributer/Admin など）があること。
   - 外部アクセス制限（IP 制限/サービスエンドポイント）を使っている場合、テスト起点からの到達可否を先に確認。

2. **Azure Load Testing リソース作成**
   - Azure Portal で「Azure App Testing」→「Azure Load Testing」を作成。
   - サブスク、RG、名前、リージョンを指定（リージョンは負荷エンジン起点になる）。

3. **テスト作成（App Service 画面から推奨）**
   - 対象 App Service → 左メニュー「Load Testing」。
   - 「Create test」
     - URL ベース: Load Testing リソース選択、テスト名、必要なら「作成後自動実行」。
     - スロットがある場合は対象スロットを選択。
     - `URL + Path + HTTP Method` を登録、必要に応じ複数リクエスト追加（最大 5）。
   - 実行条件:
     - Virtual Users / Duration / Ramp-up、または RPS。
     - エンジン 1 台あたり 250 VU 相当（大規模時は複数エンジンが自動分散）。

4. **実行**
   - 作成後自動実行か手動実行。
   - 実行中はライブでクライアント側指標（応答時間・RPS・エラー率）を監視。

5. **評価（最低限見るべき指標）**
   - クライアント側: response time / errors / throughput。
   - サーバー側: App Service Plan CPU%、Memory%、HTTP code、依存コンポーネント。
   - App Service diagnostics へのリンクを活用して、アプリ健全性を追加確認。

6. **失敗判定ルール化（運用品質ゲート）**
   - 平均応答時間、p90/p95、エラー率などで fail criteria を設定。
   - 1テストあたり 50 条件まで。
   - 条件は個別リクエスト名に対しても設定可能。
   - Auto-stop（例: エラー率が一定値超過）を有効化して、想定外連続失敗時の無駄実行を防ぐ。

7. **結果比較と回帰検知**
   - トレンド（直近 10 件）と比較ビューを使い、リリース前後で response time / エラー率 / throughput を比較。
   - ベースラインを作成して回帰を機械的に評価。

8. **CI/CD 組み込み**
   - Azure Pipelines か GitHub Actions で既存テストを commit → テスト実行。
   - 失敗時はワークフローを失敗扱いにし、次のデリバリー段階へ進めない。
   - ログと結果 CSV を保存して監査可能にする。

## 4. よくある運用上の注意（重要）
- App Service の拡張と自動スケールは併存設計を明確化。
  - HTTP ベースの自動スケール（Automatic Scaling）は App Service 側の HTTP トラフィック検知。
  - メトリクスベースのオートスケールは別機構（Autoscale）。
  - 同時有効は不可（どちらか1つ）。
- ステートレス想定なら ARR Affinity を無効化してスケールアウト性能を確保。
- アクセス制限がある場合:
  - `implicit deny` や service endpoint ルールを前提に、テスト起点 IP（または許可方法）を事前に設計。
  - private endpoint / VNet 配下の App の場合は VNet 注入シナリオが有効。
- VNet 注入では、
  - サブネットに十分な空きIP
  - NSG のアウトバウンド許可
  - IPv6 未対応
  - Public IP/Load Balancer/NSG のデプロイ制御（必要なら無効化）
  - 追加トラフィックコストを見込む、の4点が重要。

## 5. 実施時に見るべき最終チェック
- [ ] テスト設計（目的・負荷モデル）が明確か
- [ ] スケール設定（AlwaysReady / Maximum burst / スケール上限）が明確か
- [ ] fail criteria と auto-stop が設定されているか
- [ ] サーバー側指標（CPU/Memory/依存先）を同時に収集しているか
- [ ] CI/CD で回帰検知できる形になっているか
- [ ] 比較用ベースラインとトレンド記録があるか
