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
