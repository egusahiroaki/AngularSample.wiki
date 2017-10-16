# TypeScriptについて

TypeScript -> JavaScriptにコンパイルして利用。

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

## 参考

[TypeScriptチュートリアル① -環境構築編-](https://qiita.com/ochiochi/items/efdaa0ae7d8c972c8103)
[TypeScript超入門(2)：構文を理解する](https://qiita.com/ringtail003/items/7ccf992f18b768e0e633)

# 今更ESシリーズについて

## ES5より
[Property Descriptor](http://constellation.hatenablog.com/entry/20101205/1291564928)  

[strict mode（厳格モード）](https://developer.mozilla.org/ja/docs/Web/JavaScript/Strict_mode/Transitioning_to_strict_mode)

やってしまいがちなミスや曖昧な実装をエラーとして拾ってくれるようになったり、今後想定されるであろうJavaScriptの基準で構築できる。