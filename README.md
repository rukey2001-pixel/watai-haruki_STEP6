# 再提出用
# STEP6 お問い合わせフォーム

## 概要

PHP、HTML、CSS、JavaScriptを使用して、お問い合わせフォームを作成しました。

入力画面、確認画面、送信完了画面の3画面で構成されています。

## 使用ファイル

- contact.php
- confirm.php
- send.php
- style.css
- style.js

## 使用言語

- HTML
- CSS
- PHP
- JavaScript

## 画面構成

### contact.php

お問い合わせフォームの入力画面です。

以下の項目を入力できます。

- お名前
- 会社名
- メールアドレス
- 年齢
- お問い合わせ内容

フォームの送信方法はPOSTメソッドを使用しています。

### confirm.php

contact.phpからPOSTメソッドで送信された内容を受け取り、確認画面として表示します。

表示項目は以下です。

- お名前
- 会社名
- メールアドレス
- 年齢
- お問い合わせ内容

確認画面では、hiddenフィールドを使用してsend.phpへ入力内容を引き継ぎます。

また、直接confirm.phpへアクセスされた場合はcontact.phpへリダイレクトします。

### send.php

confirm.phpからPOSTメソッドで送信された内容を受け取り、送信処理を行います。

送信結果に応じて、成功または失敗のメッセージを表示します。

また、直接send.phpへアクセスされた場合はcontact.phpへリダイレクトします。

## 実行環境

Dockerを使用してPHPの実行環境を作成しました。

使用したDockerイメージは以下です。

```text
php:8.2-apache