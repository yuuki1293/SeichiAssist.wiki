# 概要
ここでは自分のwindwosPCにSeichiAssistのデバッグ環境を構築する方法を説明する。  
  
このページはdiscordサーバー「マイクラプラグイン作成広場」の`#seichiassistを動かそう`を参考にしています。
# 初めに準備するもの
## アプリケーションのインストール
必要なアプリのダウンロードとインストールを行います。  
### JDKのインストール
  
[javaダウンロード](https://java.com/ja/download/)  
最新版をダウンロード。  
[JDKダウンロード](https://adoptium.net/?variant=openjdk8)  
OpenJDK 8 (LTS) が選択されていることを確認してダウンロードする。  
### sbtのインストール
[sbtダウンロード](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Windows.html)  
### Gitのインストール
[Gitダウンロード](https://git-scm.com/downloads)  
### IntelliJ IDEAのインストール
IDEAと呼ばれている。  
[IntelliJ IDEAのダウンロード](https://www.jetbrains.com/idea/download/)
   
無料のCommunity版をダウンロードする。  
  
ここでは日本語化してない状態で進めるのでもし日本語化するなら適宜読み替えること。
### wslのインストール
Dockerを動かすのに必要。  
PowerShellに下記のコマンドでインストールできる。  
```PowerShell
wsl --install
```
### Dockerのインストール
[Docker Desktop for Windows のダウンロード](https://docs.docker.com/desktop/windows/install/)  
## アカウントの作成
### discordアカウントの作成
discordアカウントを持っていないなら[ここ](https://discord.com/register)から作成する。  
# アプリの設定
この設定は必須なので間違えないように注意。  
## DockerEngineの設定
Docker Desktopを起動する。  
`Docker Engine starting...`という表示がなくなってから、右上の歯車マークをクリックしてSettingsを開く。  
Docker Engineの書き込める場所に`"buildkit": true`があったら`"buildkit": false`に書き換える。  
  
![DockerEngine_Setting](images/DockerEngine_Setting.png)
  
`Apply & Restart`を押す。  
## discordの設定
新しいサーバーを作成します。`オリジナルの作成→自分と友達のため`。  
サーバー設定から`連携サービス→ウェブフックを作成`でウェブフックをコピーする。ウェブフックは後ほど使う。
## IDEAの設定
何かプロジェクトが開かれていたら`File→Colose Project`で閉じる。  
`Plugins→Marketplace`で`Scala`をインストールする。  
  
![IDEA_Plugin](images/IDEA_Plugin.png)  
  
再起動したら`Projects`の右上にある`Get from VCS`をクリック。  
`Repository URL`の`URL`に`https://github.com/GiganticMinecraft/SeichiAssist.git`と入力して`Clone`をクリック。
ダイアログが出てきたら`Trust Project`を選択。  
  
`src/main/resources/config.yml`をダブルクリックで開く。  
`notification: ""`に先ほど作ったdiscordのウェブフックを入力する。  
  
![IDEA_webhook](images/IDEA_webhook.png)  
# ビルド
## sbt assembly
SeichiAssistをビルドする。  
  
`Terminal`タブを開くとPowerShellが立ち上がるので、そこで以下のコマンドを実行する。  
```PowerShell
git submodule update --init --recursive
```
  
`sbt`タブをクリックして、`SeichiAssist/SeichiAssist (root)/sbt tasks/assembly`を実行する。  
`SeichiAssist (root)`がない場合はしばらく待つかアプリを再起動すると直る可能性がある。  
  
![IDEA_assembly](images/IDEA_assembly.png)  
  
ビルドが成功したら`sbt shell`タブに下記のようなログが出る。  
```PowerShell
[success] Total time: 103 s (01:43), completed 2021/10/13 22:21:06
```
  
PowerShellで
```PowerShell
sbt assembly
```
を実行することでもビルドすることができる。  
下記のように聞かれたらそのままエンターを押す。  
```PowerShell
Create a new server? y/n (default y)
```
## prepare-docker
SeichiAssistが入ったminecraftサーバーを構築する。  

IDEAの`Terminal`タブで下記のコマンドを実行するとソースコードがビルドされた後サーバーの構築が始まる。  
```PowerShell
.\prepare-docker.bat
```
初回はeulaに同意する必要があるため途中で終了する。  
`docker/spigot/serverfiles/eula.txt`が生成されているので`eula=true`に書き換える。  
`docker/spigot/eula.txt`は変更不要。  
  
再度`.\prepare-docker.bat`を実行する。  
  
このような表示が出たらサーバーの構築は完了。  
```PowerShell
spigotb_1       | [01:50:31 INFO]: Done (53.638s)! For help, type "help" or "?"
spigota_1       | [01:50:31 INFO]: Done (53.653s)! For help, type "help" or "?"
```
Docker Desktopも確認してみる。  
この様な表示になっていたら成功。
  
![Docker_Containers](images/Docker_Containers.png)
  
## ガチャデータの格納
まだDB（データベース）にガチャデータが登録されていないため、登録する。  
まず以下の2つのファイルをダウンロードする。  
- [gachadata.sql](https://redmine.seichi.click/attachments/download/895/gachadata.sql)  
- [msgachadata.sql](https://redmine.seichi.click/attachments/download/894/msgachadata.sql)  
  
次に[localhost:8080](http://localhost:8080)をブラウザで開く。  
  
![phpMyAdmin](images/phpMyAdmin_home.png)
  
このような画面が出たら左の`seichiassist`をクリックする。  
`gachadata`テーブルと`msgachadata`テーブルがあるので削除する。  
  
![phpMyAdmin](images/phpMyAdmin_seichiassist.png)
  
`インポート`タブから先ほどダウンロードした`gachadata.sql`と`msgachadata.sql`をインポートする。  
  
以上で環境構築は完了。  
一度Docker Desktopから`seichiassist`を`STOP`する。  
## Dockerの使用方法
一度Dockerでの構築が完了したら、Docker Desktopから`seichiassist`コンテナーを`START`することでサーバーを立ち上げる事ができる。  
終了するにはDocker Desktopから`seichiassist`を`STOP`する。  
ソースコードを更新した際は`.\prepare-docker.bat`を実行することでプラグインを更新できる。  
  
minecraftサーバーのコンソールは、PowerShellから`docker attach seichiassist_spigota_1`（もしくは`docker attach seichiassist_spigotb_1`）とコマンドを実行すると開ける。  
何も表示されないが、`say hello`を送信すると`[Server]`から`hello`と返ってくる。  
# SeichiAssistの動作確認
`SeichiAssist`が正しく動作しているかを確認する。  
Docker Desktopで`seichiassist`が`RUNNING`になっているのを確認して、`minecraft` `ver1.12.2`を起動する。  
マルチプレイから、ホスト名を`localhost`にして接続する。  
## 整地ワールドを作成
ログインした際にいるワールドは整地ワールドではないので整地量が増えない。  
そのため整地ワールドを作成してそこに移動する。  
このままではコマンドを打てないのでサーバーコンソールで`op [自分のMCID]`と送信する。  
自分にop権限が与えられたら`mvcreate world_SW normal`とコマンドを打つ。  
しばらく待つと`world_SW`というワールドが作成される。  
`mvtp world_SW`とコマンドを打って整地ワールドに移動する。  
ブロックを掘って整地量が増たら`SeichiAssist`の導入に成功している。