AoT Compileは Ahead of Time Compileのことで、事前にコンパイルすること。（なんの事前かを調べる）  
アプリをビルドする際に、templateのhtmlも一緒にコンパイルすること。  

開発時はAoT, 本番時はAoTを利用するみたいなユースケース（?）  

公式のAhead-of-Time Compilationについて

```
JITを使えば、ブラウザでのアプリの実行時にコンパイルが可能である。
これはJITコンパイラによって実現される。
JITコンパイルには実行時のパフォーマンスに影響があるという負の面もある。
ブラウザ表示時にコンパイルのフェイズが加わるので表示に時間がかかる。
AOTは、1つのライブラリを使って、ビルド時に一度コンパイルを走らせる。
一方JITは、異なるライブラリを使って、ユーザーの実行ごとにコンパイルを走らせる。
```


# 参考
[Ahead-of-Time Compilation](https://angular.io/guide/aot-compiler)
[AOTについて](https://qiita.com/Quramy/items/a603ddb47d6e4b3497e1)
[Angular2でAoT Compile試してみた](https://qiita.com/sisisin/items/3205ac6f0cd746e374e4#_reference-b15be319aa2f694d00ca)