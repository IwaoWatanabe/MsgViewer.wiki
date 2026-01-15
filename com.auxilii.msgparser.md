MsgViewerに組み込まれている `com.auxilii.msgparser` モジュールは Java向けの Outlook `.msg` ファイルをパースする小規模なオープンソースライブラリです。

これは Apache POIFS（POI）を利用して `.msg` ファイルをパースし、Javaのオブジェクト（Message、FileAttachment、MsgAttachmentなど）として情報を扱えるよう設計されています。

GitHub 上の公式リポジトリは おそらく [TheConfusedCat/msgparser](https://github.com/TheConfusedCat/msgparser) で、2020年10月にオーナーによりアーカイブ（read-only）化されました。以降更新は行われていません 

READMEではこのプロジェクトはもはやメンテされておらず、以下のライブラリに引き継がれている旨が明記されています：
  NOTE: this project is no longer maintained and superseded by https://github.com/bbottema/outlook-message-parser

ただアーカイブされたプロジェクトや、継承した `outlook-message-parser` は クラス名/インタフェース名/パッケージ構成が若干異なっていますので、バイナリ互換はありません。

こちらのリポジトリのコードの[API リファレンス](https://iwaowatanabe.github.io/MsgViewer/)マニュアルも生成しました。