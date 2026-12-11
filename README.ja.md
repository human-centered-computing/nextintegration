[English](README.md) · [Türkçe](README.tr.md) · [Deutsch](README.de.md) · [العربية](README.ar.md) · [Kurmancî](README.ku.md) · [Español](README.es.md) · [简体中文](README.zh-CN.md) · [日本語](README.ja.md)

# NextIntegration

> この非公開リポジトリは Framework 仕様を基に作成されています。実装、リリース、運用準備は個別に審査が必要です。Framework の元資料と履歴は保持されています。
>
> [原仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextIntegration/README.md) · [計画と分析](https://github.com/human-centered-computing/nextroadmap/tree/main/NextIntegration)

> **ローカライズ標準:** 英語が正本・既定・フォールバックです。言語選択から 8 種類の文書を開けます。 [HCC ポリシー](https://github.com/human-centered-computing/.github/blob/main/POLICIES.md#10-multilingual-and-universal-design)

## リポジトリとモジュールの依存関係

- **独立した製品リポジトリ:** [NextIntegration](https://github.com/human-centered-computing/nextintegration)
- [Framework リポジトリ一覧](https://github.com/human-centered-computing/nextlife-framework/blob/main/README.md)

**関連するモジュールとリポジトリ（設計上の参照で、実行時の統合を示すものではありません）：**

- [NextID](https://github.com/human-centered-computing/nextid) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextID/README.md)
- [NextRole](https://github.com/human-centered-computing/nextrole) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextRole/README.md)
- [NextLog](https://github.com/human-centered-computing/nextlog) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextLog/README.md)
- [NextPerson](https://github.com/human-centered-computing/next-person) · [Framework 仕様](https://github.com/human-centered-computing/nextlife-framework/blob/main/NextPerson/README.md)
- [NextConfig](https://github.com/human-centered-computing/nextconfig)

## 目的

コネクター、外部システム連携、相互運用可能なデータ交換を扱う NextLife のアプリ作業領域です。

## 設計と受け入れ基準（案）

バージョン管理されたインターフェース契約、マッピング、エラー処理、再試行、安全なサービスアクセスを定めます。正本となる記録の重複を避けます。

## アーキテクチャ

アプリケーション固有の設定、インターフェース、連携はここで管理します。共有のオープンソース Core コンポーネントは独立してバージョン管理し、このモジュールに複製せず [中央 Core カタログ](https://github.com/human-centered-computing/nextlife-framework/blob/main/Core/README.md)から参照します。

## 既存の作業

個人の NextLife リポジトリには [既存のアプリ作業領域 NextIntegration](https://github.com/muratdelen/NextLife/tree/main/apps/NextIntegration)があります。将来の評価と移行の参考資料であり、**ソースコードや構成はここにコピーされていません**。移行前に依存関係、ライセンス、プライバシー、秘密情報を確認してください。

**状態:** ドキュメントの土台のみです。移行されたアプリケーションの実装はこのリポジトリにはまだありません。
