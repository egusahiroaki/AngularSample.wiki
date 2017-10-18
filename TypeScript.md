# TypeScriptについて

TypeScript -> JavaScriptにコンパイルして利用。

詳しい情報は[こちら](http://anton0825.hatenablog.com/entry/2015/07/06/000000)

## TypeScript コンパイラのinstall

```
$ npm install -g typescript
```
## TypeScript version

```
$ tsc -v
```

## index.tsをコンパイルして実行

```
$ tsc index.ts && node index.ts
```

## ES5の機能を使った.tsファイルをコンパイルするとき

```
$ tsc --target es5 index.ts
```

## その特徴を文字で書き表してみる。

- 変数や関数に型があるので、明示的にどの型を使うかを指定できる（型注釈）
- 値からの型推論も可能  

例

```
var str: string = 'string1';
var str2 = 'string2'; // 初期化子の型から型推論されstring型を指定
```

- インターフェースの実装が可能。クラスに対して実装を強制させることが可能。
- enumも使うことができる。
- namespace（内部モジュール）で、名前空間を区切ることができる。

## 参考

[TypeScriptチュートリアル① -環境構築編-](https://qiita.com/ochiochi/items/efdaa0ae7d8c972c8103)
[TypeScript超入門(2)：構文を理解する](https://qiita.com/ringtail003/items/7ccf992f18b768e0e633)
[TypeScript早わかりチートシート【1.5.3対応】](http://www.buildinsider.net/language/quicktypescript/01#type-inference)
[TypeScriptでクラスを扱った後、さらにコードを短くしてみる。](https://qiita.com/ryo-ma/items/44c2dd522c98f4ae7ba8)

# 今更ESシリーズについて

## ES5より
[Property Descriptor](http://constellation.hatenablog.com/entry/20101205/1291564928)  

[strict mode（厳格モード）](https://developer.mozilla.org/ja/docs/Web/JavaScript/Strict_mode/Transitioning_to_strict_mode)

やってしまいがちなミスや曖昧な実装をエラーとして拾ってくれるようになったり、今後想定されるであろうJavaScriptの基準で構築できる。
