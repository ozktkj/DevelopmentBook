# メモ帳アプリ開発で学ぶ ウォーターフォール設計入門

## 教材のファイル構成

### ドキュメント

| 目次 | 内容 |
|------|------|
| [`初めに`](初めに.md) | 教材の導入・学習の進め方・作るもの・開発方針 |
| [`ウォーターフォール開発とは`](ウォーターフォール開発とは.md) | ウォーターフォール開発の特徴・フローの説明 |
| [`用語解説・仕組みの説明`](用語解説・仕組みの説明.md) | 用語集・Web アプリ・HTTP の仕組み解説 |
| [`01_要件定義`](01_要件定義.md) | 要件定義を自分で考えて書くワークシート |
| [`要件定義模範例`](要件定義模範例.md) | 要件定義の模範例（振り返り用） |
| [`02_基本設計`](02_基本設計.md) | 基本設計（画面・DB・API）ワークシート |
| [`基本設計模範例`](基本設計模範例.md) | 基本設計の模範例（振り返り用） |
| [`03_詳細設計`](03_詳細設計.md) | 詳細設計ワークシート |
| [`詳細設計模範例`](詳細設計模範例.md) | 詳細設計の模範例（振り返り用） |
| [`04_テスト`](04_テスト.md) | テスト種別・テストケース設計・テスト仕様書・バグ管理のワークシート |
| [`テスト模範例`](テスト模範例.md) | テストの模範例（振り返り用） |
| [`付録_Markdown記法`](付録_Markdown記法.md) | Markdown 記法一覧と設計書向けパターン集 |

> **注意：** `教材_統合版.md` は上記ファイルを結合した確認・評価用ファイルです。  
> 原稿は各mdファイルであり、編集は各ファイルに対して行います。

### 統合時の結合順・区切り

結合順：

1. 初めに.md
2. ウォーターフォール開発とは.md
3. 用語解説・仕組みの説明.md
4. 01_要件定義.md
5. 要件定義模範例.md
6. 02_基本設計.md
7. 基本設計模範例.md
8. 03_詳細設計.md
9. 詳細設計模範例.md
10. 04_テスト.md
11. テスト模範例.md
12. 付録_Markdown記法.md

ファイル間の区切り：

```html
<div style="page-break-before:always"></div>
```

### 画像ファイル（SVG）

各ドキュメントに埋め込まれている図解用の画像です。

| 画像名 | 役割 |
|------|----------------|
|[`images/waterfall_flow.svg`](images/waterfall_flow.svg)|ウォーターフォール式説明|
|[`images/v_model.svg`](images/v_model.svg)|V字モデル説明|
|[`images/agile_cycle.svg`](`images/agile_cycle.svg)|アジャイル式説明|
|[`images/system_architecture.svg`](images/system_architecture.svg)|システム構成図|
|[`images/webapp_flow.svg`](images/webapp_flow.svg)|Webアプリフロー|
|[`images/folder_structure.svg`](images/folder_structure.svg)|フォルダー構成図|
|[`images/flash_message.svg`](images/flash_message.svg)|フラッシュメッセージ|
|[`images/request_response.svg`](images/request_response.svg)|HTTPレスポスンス|
|[`images/redirect.svg`](images/redirect.svg)|HTTPリダイレクト|
|[`images/prg_pattern.svg`](images/prg_pattern.svg)|PRGパターン|
|[`images/screen_transition.svg`](images/screen_transition.svg)|画面遷移図|
|[`images/wireframe_list.svg`](images/wireframe_list.svg)|ワイヤーフレーム一覧|
|[`images/wireframe_new.svg`](images/wireframe_new.svg)|ワイヤーフレーム新規登録|
|[`images/wireframe_detail.svg`](images/wireframe_detail.svg)|ワイヤーフレーム詳細|
|[`images/wireframe_edit.svg`](images/wireframe_edit.svg)|ワイヤーフレーム編集|

---

## 事前準備

### 必要な環境

| 項目 | バージョン・備考 |
|------|----------------|
| Python | 3.10 以上（3.1x 系） |
| flask | 3.1 以上 |
| sqlalchemy | 2.0 以上 |
| pip | Python に同梱 |
| VSCode or Zed | エディタ（推奨） |

仮想環境の使用を前提とします

---

## 使用技術スタック

| 技術 | 役割 |
|------|------|
| **Python** | プログラミング言語 |
| **Flask** | Web フレームワーク（軽量・シンプル） |
| **Jinja2** | HTML テンプレートエンジン（Flask に同梱） |
| **SQLite3** | データベース（ファイル 1 つで動く、インストール不要） |
| **SQLAlchemy** | ORM（Python コードで DB を操作する） |
