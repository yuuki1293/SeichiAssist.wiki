# 概要

ここでは自分のパソコンにSeichiAssistのデバッグ環境を構築する方法を説明します。  

対象OS:Windows 10 / Windows 11

# 初めに準備するもの
## アプリケーションのインストール
必要なアプリのダウンロードとインストールを行います。  

### JDKのインストール

javaとJDKがインストールされていない場合はインストールします。  
  
[javaダウンロード](https://java.com/ja/download/)  
最新版をダウンロード。  

[JDKダウンロード](https://adoptium.net/?variant=openjdk8)  
OpenJDK 8 (LTS) が選択されていることを確認してダウンロード  

JDKとはJava SE Development Kitの略称で、Java言語のコンパイルを行う時に必要なものです。  
JDKのダウンロードのやり方がよくわからない場合は[このサイト](https://www.gwtcenter.com/using-adoptopenjdk/amp "AdoptOpenJDKを使う")を参考にしてください。

### sbtのインストール

[sbtダウンロード](https://www.scala-sbt.org/1.x/docs/Installing-sbt-on-Windows.html)  
msi installerをクリックしましょう。  

sbtはScalaというプログラミング言語のビルドに必要です。  
SeichiAssistの大部分はScalaで書かれています。  

### Gitのインストール

[Gitダウンロード](https://git-scm.com/downloads)  
インストールはデフォルト設定で問題ないです。

### IntelliJ IDEAのインストール
IDEAと呼ばれています。  
[IDEAのダウンロード](https://www.jetbrains.com/idea/download/)

minecraftのプラグインを記述する為のテキストエディタの一つです。  
この鯖ではIDEAを使って開発しています  

無料のCommunity版をダウンロードしましょう。  

ここでは日本語化してない状態で進めるのでもし日本語化するなら適宜読み替えてください

### wslのインストール

Dockerを動かすのに必要です。  
PowerShellに下記のコマンドでインストールできます。  

```PowerShell
wsl --install
```

### Dockerのインストール

[Docker Desktop for Windows のダウンロード](https://docs.docker.com/desktop/windows/install/)  

Dockerはminecraftサーバーやデータベースサーバーを動かすために必要です。  
すでにDockerが入ってたら、下記のコマンドでdocker composeが入っているか確認してください。
```PowerShell
docker-compose --version
```

## アカウントの作成
### discordアカウントの作成

discordアカウントを持っていないなら[ここ](https://discord.com/register)から作成してください。  

### GitHubアカウントの作成

必須ではないです。  
GitHubアカウントを持っていないなら[ここ](https://github.com/)から作成してください。  

## アプリの設定
ここではアプリの設定をします。  
この設定を間違えるとビルドできないので失敗したらここをもう一度確認して下さい。  
### DockerEngineの設定

Docker Desktopを起動しましょう。  
`Docker Engine starting...`という表示がなくなってから、右上の歯車マークをクリックしてSettingsを開きます。  
Docker Engineの書き込める場所に`"buildkit": true`があったら`"buildkit": false`に書き換えます。  
  
![DockerEngine_Setting](images/DockerEngine_Setting.png)
  
`Apply & Restart`を押します。  

### discordの設定

ブラウザ版もしくはアプリを開きます。  
新しいサーバーを作成します。`オリジナルの作成→自分と友達のため`でよいです。  
サーバー設定から`連携サービス→ウェブフックを作成`でウェブフックをコピーします。ウェブフックは後ほど使います。

### IDEAの設定

何かプロジェクトが開かれていたら`File→Colose Project`で閉じます。  
`Plugins→Marketplace`で`Scala`をインストールしましょう。  
  
![IDEA_Plugin](images/IDEA_Plugin.png)  
  
再起動したら`Projects`の右上にある`Get from VCS`をクリックします。  
`Repository URL`の`URL`に`https://github.com/GiganticMinecraft/SeichiAssist.git`と入力して`Clone`をクリックします。
ダイアログが出てきたら`Trust Project`を選択します。  
  
`src/main/resources/config.yml`をダブルクリックで開きます。  
153行目あたりにある`notification: ""`に先ほど作ったdiscordのウェブフックを入力します。  
  
![IDEA_webhook](images/IDEA_webhook.png)  
  
IDEAではデフォルトで自動保存されるので×印を押して`config.yml`を閉じましょう。  

## ビルド
### sbt assembly
SeichiAssistをビルドします。  
  
IDEAの下の`Terminal`を開くとPowerShellが立ち上がるので、そこで以下のコマンドを実行します。  
```PowerShell
git submodule update --init --recursive
```
  
右上の`sbt`をクリックして、`SeichiAssist/SeichiAssist (root)/sbt tasks/assembly`をダブルクリックで実行します。  
`SeichiAssist (root)`がない場合はしばらく待つかアプリを再起動してください。  
  
![IDEA_assembly](images/IDEA_assembly.png)  
  
ビルドが成功したらIDEAの下にある`sbt shell`に下記のようなログが出ます。  
```PowerShell
[success] Total time: 103 s (01:43), completed 2021/10/13 22:21:06
```
  
失敗した場合は、sbtとJDKがインストールされているか、webhook urlが書き込まれているかを確認してください。  
  
PowerShellで
```PowerShell
sbt assembly
```
を実行することでもビルドすることができます。  

### prepare-docker
SeichiAssistが入ったminecraftサーバーを構築します。  
  
そこで下記のコマンドを実行するとソースコードがビルドされた後サーバーの構築が始まります。  
```PowerShell
.\prepare-docker.bat
```
下記のように聞かれたらそのままエンターを押します。  
```PowerShell
Create a new server? y/n (default y)
```
初回はeulaに同意する必要があるため途中で終了します。  
