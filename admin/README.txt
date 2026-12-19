ADMIN CENTER 0.1 / LAB 0.4 配布版
既存LAB 0.3を保持しadminフォルダのみ追加。公開URL /omiya-works-lab/admin/ 。一般サイトにリンクなし。HTMLは公開されるがデータはGoogle OAuthとGA権限で保護。トークンはメモリのみ。秘密鍵不要。テストユーザー登録と承認済み生成元 https://oomiyasyoukai.github.io が必要。
GA管理→カスタム定義でイベントスコープのカスタムディメンション puzzle_id, game_version とカスタム指標 play_seconds（秒）を登録。反映まで時間がかかり過去データには遡及しない。未登録項目はエラー表示。他の集計は独立。
ローカルでは認証不可。公開後にGoogle認証で確認。PC移行は同じURLとGoogleアカウント。プロパティID 570999217 は先のGA画面URLから取得。通常レポートの遅延、API上限、テスト認証期限あり。
