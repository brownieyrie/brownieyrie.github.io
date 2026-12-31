# 和太鼓リズム

民俗芸能の太鼓リズムを録音・再生して練習するWebアプリです。

## 公開URL
https://brownieyrie.github.io/taiko-rhythm/

## 現在の初期実装
- 4レーン（左カッ・左ドン・右ドン・右カッ）
- タッチ操作と D / F / J / K キー操作
- PERFECT / GREAT / GOOD の表示（BADなし）
- 録音モード：WAV伴奏を流しながら入力し、ミリ秒単位のJSON譜面を書き出し
- 楽曲登録：JSON譜面と音声ファイルをIndexedDBへ保存
- 速度・判定幅・音量設定
- サンプル「かえるの合唱」

## 譜面JSON形式
```json
{
  "version": 1,
  "title": "獅子舞・庭入り",
  "offsetMs": 0,
  "notes": [
    { "timeMs": 1250, "lane": 1 },
    { "timeMs": 1800, "lane": 3 }
  ]
}
```

lane は 0=左カッ、1=左ドン、2=右ドン、3=右カッです。timeMs は伴奏開始からのミリ秒です。

## 保存について
登録した楽曲データは利用中のブラウザのIndexedDBに保存されます。別の端末やブラウザには自動同期されません。バックアップ・共有には譜面JSONと伴奏WAVを別途保管してください。


## サンプル曲の参考資料
「かえるの合唱」の旋律は、以下の無料公開旋律譜を参考にし、アプリ内で独自の音色・伴奏・太鼓パターンに編曲しています。公開譜面そのものや既存ゲームの譜面データを転載したものではありません。
- [かえるの合唱（無料公開旋律譜 / mu-tech.org）](https://mu-tech.org/scoreSSL/kaeru.pdf)

## 太鼓リズム・音源について
- サンプル譜面は100 BPM・4/4拍子、冒頭2小節の導入後に演奏を開始します。市民講座の基礎打ち資料にある「ドン」の反復、「ドッコイ」、「ド・ドン・コ・ドン」などの基本形を参考に、練習用として独自に構成しています。特定地域の祭囃子や伝承曲の完全再現を称するものではありません。
- リズムの参考：[真岡市公民館「和太鼓～基礎打ち～天地」基本のリズム](https://www.city.moka.lg.jp/material/files/group/31/gakuhukihon.pdf)
- 太鼓の実音サンプル：[Taiko2 (short) - Wikimedia Commons](https://commons.wikimedia.org/wiki/File:02_Taiko2.ogg_(short).ogg)。作者表記：Singapore Wind Symphony's Percussion Ensemble。ライセンス：CC0 1.0。アプリでは音の一部を切り出し、再生速度を調整して打音として使用します。
- 和太鼓の口唱歌・地域差の参考：[立命館大学「日本を伝える ― 和太鼓ドン ―」](https://www.ritsumei.ac.jp/features/culture/wadaiko/)
