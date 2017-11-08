- [公式サイト](https://angular.io/guide/ngmodule)
- [公式サイトのサンプル](https://embed.plnkr.co/?show=preview)
- [利用例 github](https://github.com/Yamamoto0525/NgChat/blob/4e1783fa686497bf6f14ec59678c150a97bfde46/src/app/app.module.ts)
- [NgModule導入について](https://ng2-info.github.io/2016/07/preparing-for-ngmodule/)

NgModuleは

- ディレクティブ（コンポーネントもこれの一つ）
- パイプ
- サービス


等をひとまとめにしたモジュールを宣言するためのAPI。

NgModuleの中身としては

- declarations
  - ディクレクティブとパイプを登録する場所で、登録したものは、そのモジュール内ならどこでも使えるようになる。

- providers
  - このプロパティは、そのモジュールのトップレベルのプロバイダを宣言する場所

- **imports**（大事）
  - 自分のモジュールに別のモジュールを取り込むことができる

- exports
  - ここでは、そのモジュールがimportsに設定された時に提供するディレクティブとパイプを指定する。

ここから以下がたまに使うやつ

- bootstrap

  - アプリケーションのエントリポイントになるコンポーネントを指定する。

- entryComponents（一番難しい）
  - オフラインコンパイルを行う時にエントリポイントとなるコンポーネントを指定する。
  

- アプリケーションのエントリポイントになるコンポーネント
- Lazy Loadingのよって実行時にあとから読み込まれるコンポーネント

の以上のどちらかに当てはまるコンポーネントを指定する。
