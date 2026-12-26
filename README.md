# flightportal

FOP・マイル・LSP計算と為替コンバーターのソースを管理する。

- [FOP・マイル・LSP計算](https://tkshmrkm.github.io/flightportal/fop_calculator.html)
- [為替コンバーター](https://tkshmrkm.github.io/flightportal/currency_converter.html)

My Portalの入口は [private.mrkn55.com](https://private.mrkn55.com/) にあり、Cloudflare Accessのログインが必要。GitHub Pagesのルートはこの入口へ転送する。ポータル本体とカードの札は `private-site/site/index.html` で管理する。

## このリポジトリに置くもの

公開できる道具のソースを置く。FOP計算で利用者が入力した実績や目標は各ブラウザに保存する。ソースに個人の記録や数値を含めない。ブラウザで動くコードにAPIキーを書かない。サーバー側で使う鍵はWorkerのSecretで管理する。

自宅の地名や連絡先、予約番号や渡航書類、金額や資産、カード情報、会社料金、APIキー、業務上の調査メモは置かない。公開したファイルは、あとで消してもキャッシュや複製が残ることがある。

## 更新の手順

1. リポジトリを最新にして編集する。
2. 差分を確認し、個人情報や秘密情報が入っていないことを確かめる。
3. commitして `main` にpushする。GitHub Pagesが更新され、`notify-private-site.yml` の通知を受けたprivate-siteのGitHub Actionsが道具をCloudflare Workersにも配備する。
