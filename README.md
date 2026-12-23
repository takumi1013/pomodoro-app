# pomodoro-app
## 主な機能
1. ２５分作業、５分休憩を基準としたポモドーロタイマー
  1. 連続機能
  1. 音声お知らせ
  1. ポモドーロ回数集計

1. 日ごとに書けるメモ
  1. ログインで可能
  1. １日１件
  1. 追記可能

## 作った経緯
自身がポモドーロアプリを使用している時、１ポモドーロ終了後開始ボタンを押し忘れて計測しないことが多々あったので

## テーブル設計
```
users
  └─ has_many :daily_notes

daily_notes（1日1件）
  ├─ user_id        （誰の）
  ├─ noted_on       （何日の / date型）
  ├─ body           （その日のメモ本文）
  └─ pomodoro_count （完了したポモドーロ数 / デフォルト0）
      └─ has_many :entries

entries（追記）
  ├─ daily_note_id
  └─ body
  ```