# tategaki_setting

縦書き小説本文をLibreOffice Writerで作成し、印刷所へ渡せるPDFに書き出すためのテンプレート集です。

このリポジトリは縦書き設定ファイルだけを管理します。原稿本文、日付別作業フォルダ、その他の書類は管理対象にしません。

## Files

- `tategaki_novel_pro.odt`
  - 小説本文用の編集ファイルです。まずはこちらを開いて本文を書き換えます。
- `tategaki_novel_pro.ott`
  - LibreOffice Writer用テンプレートです。新しい原稿を作る時に使います。
- `novel_typesetting_rules.md`
  - 数字、アルファベット、三点リーダー、ダッシュなどの表記ルールです。
- `pdf/tategaki_novel_pro.pdf`
  - PDF書き出し確認用のサンプルです。
- `tategaki.odt`
  - 初期版の縦書き原稿ファイルです。

## Main Settings

- 用紙サイズ: A5
- 文字方向: 縦書き、右から左
- 本文フォント: IPAexMincho
- 見出しフォント: IPAexGothic
- 本文サイズ: 10pt
- 行間: 165%
- 余白: 上16mm、下16mm、左17mm、右22mm
- ノンブル: フッター中央

右綴じの小説本文を想定して、ノド側の余白を広めにしています。印刷所から指定がある場合は、印刷所の入稿ガイドを優先してください。

## Fonts

この環境では以下のフォントを使用・確認しています。

- IPAexMincho
- IPAexGothic
- IPAMincho
- IPAGothic
- Noto Serif CJK JP
- Noto Sans CJK JP
- IPAmjMincho
- HanaMinA
- HanaMinB

PDF入稿前に、使用フォントがPDFへ埋め込まれていることを確認してください。

```bash
pdffonts pdf/tategaki_novel_pro.pdf
```

`emb` が `yes` になっていれば埋め込み済みです。

## Writing Rules

縦書き本文では、半角英数字や半角記号が横倒しになりやすいため、本文は全角寄せを基本にします。

- 数字: `２０２６年`, `３人`
- 自然な本文数字: `一人`, `二、三日`
- アルファベット: `ＡＩ`, `ＵＳＢ`, `Ｗｅｂ`
- 三点リーダー: `……`
- ダッシュ: `――`
- 感嘆符・疑問符: `！`, `？`, `！？`
- 括弧: `「」`, `『』`, `（）`

詳しくは `novel_typesetting_rules.md` を参照してください。

## Export PDF

LibreOffice Writerで `tategaki_novel_pro.odt` を開きます。

1. `ファイル` -> `次の形式でエクスポート` -> `PDFとしてエクスポート`
2. 書き出したPDFを開いて、縦書き、ページ順、ノンブル位置を確認
3. `pdffonts` でフォント埋め込みを確認
4. 印刷所の指定に合わせて、用紙サイズ、余白、塗り足し、PDF形式を確認

コマンドで書き出す場合:

```bash
libreoffice --headless --convert-to pdf --outdir pdf tategaki_novel_pro.odt
```

## Notes

表紙、背幅、塗り足し、トンボが必要なデータは、本文ファイルとは分けて作成するのが安全です。このリポジトリは本文PDF作成を主目的にしています。
