Welcome to the MsgViewer wiki!

こちらのパッケージは、Microsoft OutLook の、単一メール・ファイルである .msg ファイルを読み込んで、その内容を表示する Javaアプリコードが含まれます。
手元で機能の一部を別用途に利用したくて、フォークしましました。

[オリジナル](https://github.com/lolo101/MsgViewer)は 2026年１月現在、Java17向けでビルドされていますが、手元では JRE8で利用できるようにコードを修正します。
（実行環境として Java11,17 は継続できるようにします。）

またビルドツールとして gradle を利用する形態にします。
