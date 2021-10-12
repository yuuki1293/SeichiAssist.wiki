# 概要

ここでは自分のパソコンにSeichiAssistのデバッグ環境を構築する方法を説明します。  
何かわからないところがあれば

対象OS:Windows 10 / Windows 11

# 初めに準備するもの
## JDKのインストール

javaとJDKがインストールされていない場合はインストールします。  
  
[javaダウンロード](https://java.com/ja/download/) 最新版をダウンロード。  
  
JDKとはJava SE Development Kitの略称で、Java言語のコンパイルを行う時に必要なものです。  
[JDKダウンロード](https://adoptopenjdk.net/?variant=openjdk8&jvmVariant=hotspot) OpenJDK8 , Hotspotを選択済み。  

JDKのダウンロードのやり方がよくわからない場合は[このサイト](https://www.gwtcenter.com/using-adoptopenjdk/amp "AdoptOpenJDKを使う")を参考にしてみてください。

## Gitのインストール

[Gitダウンロード](https://git-scm.com/downloads)  
インストールはデフォルト設定で問題ないです。

## IntelliJ IDEAのインストール

[IDEAのダウンロード](https://www.jetbrains.com/idea/download/)

minecraftのプラグインを記述する為のテキストエディタの一つです。  
この鯖ではIDEAを使って開発しています  

無料のCommunity版をダウンロードしましょう。  

## wslのインストール

```PowerShell
wsl --install
```

## Dockerのインストール



## GitHubアカウントの作成

GitHubアカウントを持っていないなら[ここ](https://github.com/)からサインアップしてください。

