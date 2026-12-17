# IgrDataGrid IgrNumericColumnのテキストを左寄せにする方法

IgrDataGrid の `IgrNumericColumn` に表示するテキストを、左寄せにするサンプルです。
`IgrNumericColumn` の `horizontalAlignment` プロパティに `left` を指定すると、数値のテキストが左寄せになります。

詳しい解説は、KB 記事「[IgrDataGrid IgrNumericColumnのテキストを左寄せにする方法](https://kb.jp.infragistics.com/?p=6721)」を参照してください。

## ポイント

- [src/MyGrid.tsx](src/MyGrid.tsx): `Age` 列の `IgrNumericColumn` に `horizontalAlignment="left"` を指定しています。

## 実行方法

Node.js と npm が必要です。以下のコマンドで実行できます。

```powershell
npm install
npm start
```

このサンプルは、作成時点の版 (IgrDataGrid) のまま保存してあります。

## ライセンス

このリポジトリは Unlicense で公開されています。詳細は [LICENSE](LICENSE) を参照してください。
