# まさき整形 Medical Flow Site Demo

サイネージ連動型・シンプル患者案内サイトのデモ版です。

## 内容

- 初診・再診の流れ
- 骨密度検査
- 採血結果
- MRI予約
- 文書・診断書
- 労災・自賠責
- 10割負担案内
- 混雑時の外出案内
- PRP / APS
- 抗体検査
- 料金・文書料
- FAQ
- 更新モード付き

## GitHub Pagesで公開する手順

1. GitHubで新しいリポジトリを作成
2. このフォルダ内の `index.html` と `README.md` をアップロード
3. リポジトリの `Settings` を開く
4. 左メニューの `Pages` を開く
5. `Build and deployment` の `Source` を `Deploy from a branch` にする
6. Branchを `main`、Folderを `/root` にして保存
7. 数分後に公開URLが表示される

## 注意

このデモは静的HTMLです。  
更新モードで編集した内容は、まずブラウザ内での確認用です。  
実運用では、更新内容をJSONとして書き出し、公開ファイルへ反映する運用にしてください。

## 推奨運用

最初は以下のような使い方が現実的です。

- 院内サイネージのQRコード先として使う
- 初診・再診・検査・文書料などの案内ページとして使う
- お知らせ・料金表・FAQの更新を月額管理メニューに含める

---

DIAKAREN Medical Flow Design prototype.
