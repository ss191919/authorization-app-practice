# authorization-app-practice

## 概要
COACHTECH 教材 Tutorial 10-3「認可機能 ハンズオン演習」で作成した成果物です。
LaravelのPolicyを使用し、投稿の作成者のみが編集・削除できる認可機能を実装しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- Policy / Gate（認可）
- Laravel Fortify（認証）

## 学んだこと
- Policyを利用して認可ロジックを管理する方法
- コントローラーで$this->authorize() を使用した認可チェック
- Bladeの @can ディレクティブによる画面表示制御

## 動作確認
1. Dockerコンテナを起動、./vendor/bin/sail up -d
2. ブラウザで http://localhost にアクセス
3. ユーザーA・ユーザーBでログインし、以下を確認
- 自分の投稿にのみ「編集」「削除」ボタンが表示される
- 他人の投稿には「編集」「削除」ボタンが表示されない
- 他人の投稿の編集URLへ直接アクセスすると403エラーが表示される