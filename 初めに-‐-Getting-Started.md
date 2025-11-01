このテンプレートを用いて開発を始める方法を示します。
This is how to start developing with this template.

1. Copy template   
まず、このレポジトリをテンプレートとしてコピーしてください。2通り方法があります。
First, please copy this repository as a template. There are two ways.
- フォークする/Fork it   
右上のフォークボタンを押してこのレポジトリをフォークします。
フォークを行うと、このレポジトリの履歴を受け継いた状態で新たなレポジトリが作成されます。
また、githubのweb UI上でテンプレート側の変更を取り入れるという操作も可能です。
- [テンプレートとして使用する](https://github.com/new?template_name=web_template&template_owner=Marusoftware)   
右上の"Use as template"ボタンを押すと、このレポジトリの内容だけを引き継いで新たなプロジェクトが作成されます。
(このレポジトリの履歴は引き継がれません。)

2. Rewrite stub "changeme" project name   
このテンプレートでは、パッケージマネージャなどのプロジェクト名が"changeme"に設定されています。
手順1を行ったあと、新たなレポジトリにてすべての"changeme"をあなたのプロジェクト名に変更してください

3. 開発環境の準備   
開発環境を立ち上げる前に、docker CE(composeプラグインも必須です)をインストールしておく必要があります。
インストール方法は、[こちら](https://docs.docker.com/engine/install/)をご覧ください(なお、WindowsやmacOSへのインストール時には、CEは利用できませんので、代わりにdocker desktopをインストールしてください)。

> Tips:   
> Windowsへのdocker desktopインストールの際には、先にWSLを使用できる状態にすることをおすすめします。
> なお、このレポジトリをWSL環境下にcloneする必要は基本的にはありません。

4. 開発を始める   
「[開発環境について](./開発環境について-‐-About-development-environment)」ページにて開発環境に関する説明を行っています。ここでは、各フレームワークに関することも説明しています。