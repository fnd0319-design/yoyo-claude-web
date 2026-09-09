# 開発フォルダのセットアップ手順（Windows）

## 結論：どこに置くか

```
C:\Users\<ユーザー名>\dev\health-app
```

環境変数を使うと `%USERPROFILE%\dev\health-app` です。
**OneDrive の中には置かない**、**パスは半角英数字にする**、この2点が要点です。

## なぜ OneDrive の中に置かないのか

1. **同期が重くなる** — `node_modules` などは数万個の小さいファイルになります。
   OneDrive はこれを1つずつ同期しようとするため、CPU とディスクを常に食い続けます。
2. **ビルドが壊れることがある** — 同期中は OneDrive がファイルをロックします。
   ビルドツールが書き込もうとした瞬間にロックされていると、原因の分かりにくいエラーになります。
3. **`.git` フォルダが壊れるリスク** — Git は複数ファイルを同時に書き換えます。
   その途中の状態が同期されると、リポジトリが壊れることがあります。
4. **バックアップは GitHub が担当する** — コードのバージョン管理とバックアップは Git と
   GitHub の仕事です。OneDrive と二重にやる意味がなく、むしろ競合の原因になります。
5. **「ファイル オンデマンド」の罠** — OneDrive は使っていないファイルを実体のない
   プレースホルダーに変えます。ツールが読もうとして失敗することがあります。

## なぜパスを半角英数字にするのか

- 現状のパス `...\デスクトップ\Claude Code本気AI\体調管理アプリ` には、
  **日本語・空白・長いパス**の3つが揃っています。
- 開発ツールの一部（特に古い npm パッケージや Python のライブラリ）は、
  日本語や空白を含むパスで動かないことがあります。
- Windows にはパス長 260 文字の制限があり、`node_modules` の深い階層で引っかかります。
  出発点のパスは短いほど安全です。

## セットアップ手順

PowerShell（Windows ターミナル）を開いて、上から順に実行してください。

### 0. Git が入っているか確認

```powershell
git --version
```

`git : 用語 'git' は...認識されません` と出たら、先に
[Git for Windows](https://gitforwindows.org/) をインストールしてください。

### 1. 作業フォルダを作る

```powershell
mkdir "$env:USERPROFILE\dev" -Force
cd "$env:USERPROFILE\dev"
```

### 2. リポジトリを取得する

```powershell
git clone https://github.com/fnd0319-design/yoyo-claude-web.git health-app
cd health-app
```

### 3. 作業ブランチに切り替える

```powershell
git checkout claude/health-app-project-setup-mvdfbw
```

### 4. Claude Code を起動する

```powershell
claude
```

起動したフォルダがそのままプロジェクトフォルダになり、`CLAUDE.md` が自動で読み込まれます。

## 今ある OneDrive の「体調管理アプリ」フォルダはどうするか

**資料置き場として残す**のがおすすめです。

- 置いてよいもの：手書きメモ、参考にしたいアプリのスクリーンショット、仕様の下書き、
  紙の資料をスキャンした PDF など
- 置かないもの：ソースコード、`node_modules`、`.git`

コードは `dev\health-app` に、資料は OneDrive に、と役割を分けると迷いません。
資料をプロジェクトに取り込みたくなったら、`docs/` にコピーして Git で管理します。
