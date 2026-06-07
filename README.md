# Song Composer

J-POP曲作り用の Cursor エージェント設定です。

## 含まれるもの

| 種類 | パス | 用途 |
|------|------|------|
| サブエージェント | `.cursor/agents/song-composer.md` | 曲作り専門のエージェントを呼び出す |
| スキル | `.cursor/skills/song-composition/` | 通常チャットで曲作り支援を有効化 |

## 使い方

### サブエージェント

チャットで次のように依頼します:

```
song-composer サブエージェントで、失恋テーマのミドルテンポ曲を作って
```

### スキル

曲作りの話題で会話すると、エージェントがスキルを参照します。明示的に使う場合:

```
@song-composition 夏の終わりをテーマにサビの歌詞だけ作って
```

## カスタマイズ

- ジャンルや作詞方針を変えたい → `.cursor/agents/song-composer.md` を編集
- 出力テンプレートを変えたい → `.cursor/skills/song-composition/SKILL.md` を編集
- 詳細ルールを追加 → `reference.md` に追記

## 曲データの保存

作成した曲は `songs/<曲名>/` に保存することを推奨します（`lyrics.md`, `chords.md` など）。
