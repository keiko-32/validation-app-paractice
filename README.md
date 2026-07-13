# validation-app-practice

## 概要
COACHTECH 教材 Tutorial 9-6「バリデーション ハンズオン演習」で作成した成果物です。フォームリクエストを使用したバリデーションと日本語エラーメッセージを備えたユーザー登録フォームを作成しました。

## 使用技術
- PHP 8.x
- Laravel 10.x
- FormRequest
- Laravel Sail
- MySQL
- Blade
- Eloquent
- バリデーション


## 学んだこと
- FormRequestを使うことでControllerから入力チェックを分離できること
- rules()メソッドでバリデーションルールを定義し、messages()メソッドで独自のエラーメッセージを設定すること
- @errorを使ってエラー時にメッセージを表示し、old()を使ってフォームの入力値を保持する方法

## 詰まったところ
- Controller名を間違えて入力し、途中で正しい名前に変更した際、ファイル名とクラス名が一致せずPSRのエラーが出た。ファイル名とクラス名を統一することで解決した。
- Routeで直接viewを返す方法と、Controllerのcreate()へ処理を渡す方法が混乱した。解決方法としてGET/registerはcreate(),POST/registerはstore()へ渡すよう整理した。
- authorize()がfalseだと403エラーになること。trueに変更することで解決した。

## 動作確認
```bash
sail up -d
```

-ブラウザで以下へアクセスします。
http://localhost/register
- /registerにアクセスすると登録フォームが表示される
- 空のまま送信すると日本語のエラーメッセージが表示される
- 名前が51文字以上だとエラーになる
- メール形式が不正だとエラーになる
- パスワードが7文字以下だとエラーになる
- パスワード確認が一致しないとエラーになる
- 正しく入力すると登録完了画面が表示される

## 確認画面

### 登録フォーム
![登録フォーム](images/register.png)

### バリデーションエラー画面
![登録エラー画面](images/register.error.png)

### 登録完了画面
![登録完了画面](images/Registration.png)
