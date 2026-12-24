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

## テーブル設計(ER図)
```mermaid
erDiagram
    users ||--o{ daily_notes : "has_many"
    daily_notes ||--o{ daily_note_entries : "has_many"

    users {
        bigint id PK
        string username UK "ログインID (NOT NULL)"
        string crypted_password "Sorceryが暗号化したパスワード (NOT NULL)"
        string salt "Sorceryが使うsalt"
        datetime created_at
        datetime updated_at
    }

    daily_notes {
        bigint id PK
        bigint user_id FK "誰の (user_id + noted_on の複合ユニーク)"
        date noted_on "何日の (NOT NULL)"
        text summary "その日の振り返り・まとめ (NULL可)"
        integer pomodoro_count "完了したポモドーロ数 (NOT NULL, default: 0)"
        datetime created_at
        datetime updated_at
    }

    daily_note_entries {
        bigint id PK
        bigint daily_note_id FK
        text body "作業ログ・追記本文 (NOT NULL)"
        datetime created_at
        datetime updated_at
    }
```