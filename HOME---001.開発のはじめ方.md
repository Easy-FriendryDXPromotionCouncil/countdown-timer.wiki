## 1.Visual Studio CodeとNode.js(最新 LTS バージョン)をインストール
* [こちらのページ](https://docs.microsoft.com/ja-jp/office/dev/add-ins/develop/develop-add-ins-vscode) を参考に、VSCodeとNode.jsをインストールする。
* 『最新バージョンの Yeoman と Office アドイン用の Yeoman ジェネレーター』は、最初にプロジェクトを作る際に必要なものだと思うので、リポジトリからcloneする場合は不要だと思う。
* [こちらのページ](https://docs.microsoft.com/ja-jp/office/troubleshoot/office-suite-issues/cannot-open-add-in-from-localhost)を参考に、『オプション 1: コマンドを使用してローカルループバック適用除外を追加する』をやっておく。4のDebuggingのときに、この設定追加が必要になる。

## 2.[countdown-timer](https://github.com/Easy-FriendryDXPromotionCouncil/countdown-timer) のリポジトリからclone
` git clone git@github.com:Easy-FriendryDXPromotionCouncil/countdown-timer.git`

## 3.node_modulesのインストール
* **Node.js command prompt** を開く
* ローカルのcountdown-timerリポジトリに移動
* ` npm install`

## 4.Debuggingをスタートしてみる（開発環境の動作確認）

作成中・・・