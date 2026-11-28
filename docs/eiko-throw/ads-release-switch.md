# 広告ID（審査提出の直前に切り替える）

現在のビルドはGoogleの**テスト用ID**を使用しています（自分の端末で本番広告をタップしてアカウント停止になることを防ぐため）。

| 項目 | テスト用（現在） | 本番（審査提出時に切り替え） |
|---|---|---|
| アプリID（Info.plist の GADApplicationIdentifier） | ca-app-pub-3940256099942544~1458002511 | ca-app-pub-5413494138817739~6474534613 |
| インタースティシャル（eiko-throw/index.html の Ads.unitIdIOS） | ca-app-pub-3940256099942544/4411468910 | ca-app-pub-5413494138817739/8909126266 |

App Store Connect のアプリID: 6840194685

切り替え手順：上記2か所を本番の値に書き換え、mainへ反映してから testflight ワークフローを実行する。

## 切り替え済み（2026-11-28）
審査提出用のビルドで、本番IDに切り替えた（index.html の unitIdIOS、Info.plist の GADApplicationIdentifier）。
