# Masafusa Onoue — static academic website (draft)

## ローカルで見る
ZIPを展開して、`index.html` を Safari / Chrome などで開いてください。Wix、Node.js、Python、サーバーは不要です。
HTMLを編集するには VS Code 等のテキストエディタで開いて保存し、ブラウザを再読み込みします。

- index.html: Home
- research.html: Research
- cv.html: CV
- publication.html: Publications
- links.html: Links
- ja.html: 日本語
- assets/style.css: 全ページのデザイン

## 写真・図
既存サイトの画像URLを使い、ローカルファイルを優先して読み込む構成です。
画像ファイル本体はこの環境のネットワーク制約により収録できていません。
Wixの画像を自分でダウンロードし、以下の名前で assets/ に保存すると、オフラインで画像も表示できます。
- portrait.jpg: https://static.wixstatic.com/media/16991c_3eb043adca8f4bea93a93338517149cf~mv2_d_2448_3264_s_4_2.jpg
- quasar-survey.png: https://static.wixstatic.com/media/16991c_5ba038c70c55460ca0db33d5d7b7668d~mv2.png
- quasar-spectrum.png: https://static.wixstatic.com/media/16991c_a1b91092a6044383b358418ba0875245~mv2.png

## GitHub Pagesで公開（公開前にご自身で内容をご確認ください）
1. 新規GitHubリポジトリを作成します。
2. このフォルダ内のファイルをすべてリポジトリのルートに置きます。
3. Settings → Pages → Deploy from a branch、main / (root) を選択します。
4. 公開URLで動作を確認します。
5. 既存ドメインを移行する場合は、公開サイトが完成した後でGitHub PagesのCustom domain設定とドメインのDNS設定を変更します。Wixの契約やDNS設定は先に解除しないでください。

現在のWixサイト（https://www.masafusaonoue.com/）の情報を参照した初稿です。文言を整理しており、既存の全情報・全リンク・全画像を完全に移植したものではありません。日本語ページの所属のみ現所属に合わせて更新しています。Researchの古い記述や未完成箇所も文言を再整理しました。ADSリンクは論文タイトルによる検索リンクです。外部リンク・最新研究成果・画像・経歴・住所については、公開前に確認してください。旧URL（/research, /cv, /publication 等）との互換性は本番移行時に確認し、必要ならリダイレクト等を設定してください。
