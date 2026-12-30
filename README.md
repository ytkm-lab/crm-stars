# CRM Stars 0.1.0-beta.1

[ご要望・不具合報告 / Feedback & bug reports](https://yutakemo-app.yutakemo.workers.dev/support) · 非公開 / Private

CanonのRAW動画（.CRM）に記録された星を、エクスプローラーの「評価」列で確認できる拡張機能です。EOS R5 Mark IIの実写ファイルで星の表示を確認済みです（試験版）。

[**Download / ダウンロード**](https://github.com/ytkm-lab/crm-stars/releases/tag/v0.1.0-beta.1) · [日本語](https://yutakemo-app.yutakemo.workers.dev/crm-stars) · [English guide](https://yutakemo-app.yutakemo.workers.dev/en-crm-stars)

<img src="./preview.svg" width="580" alt="CRM Stars File Explorer example">

*Illustration / エクスプローラーの表示例（模式図）*

## Canon CRM star ratings in Windows File Explorer

See in-camera star ratings alongside your .CRM files in the Rating column. This read-only beta has been tested with EOS R5 Mark II footage.

1. Download CRMStars-0.1.0-beta.1-x64.zip under Assets. This unsigned beta requires Windows x64.
2. Extract the ZIP and run CRMStarsSetup.exe as administrator.
3. Reopen the folder in Details view. Right-click a column heading, choose More and check Rating.
4. Only embedded XMP ratings are supported. A blank can mean an unreadable rating. Check the camera before deleting footage.
5. Run the same installer again to uninstall.

This repository distributes binaries and documentation. The source code is private.

Windows x64 向けのエクスプローラー拡張です。Canon RAW動画（.CRM）に埋め込まれた XMP の Rating が1〜5なら「評価」列に星を表示します。動画の書き換えや外部送信は行いません。キヤノンの公式製品ではありません。

## 試用前に
EOS R5 Mark II の実写ファイルで星の表示を確認済みです。

ファイルの先頭と末尾各1 MiB、一部のメタデータ領域だけを検索します。別ファイルに保存された評価は対象外です。空欄には未評価と読み取り不能の両方が含まれます。星だけを根拠に素材を削除しないでください。

## 導入と解除
1. ZIPを展開します。署名のない試験版です。配布元と SHA256 を確認してください。
2. CRMStarsSetup.exe を管理者権限で実行します。全ユーザー向けに Program Files の CRM Stars に DLL を配置し、.crm のプロパティハンドラーを登録します。別のハンドラーがある場合は中止します。
3. フォルダーを開き直し、詳細表示で列見出しを右クリックし、「その他」から「評価」を選びます。
4. 解除するには同じ EXE を再実行し、アンインストールを選びます。DLL が使用中の場合は再起動後に残った Stars.dll を確認してください。
