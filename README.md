# 中野 剛 (Go Nakano)

🌐 **ポートフォリオ：** [gonakano.com](https://gonakano.com)

立命館大学 情報理工学部 実世界情報コースの4年生で、2027年4月に大学院へ進学し、2029年3月に修了する予定です。RM2C研究室で、足の動きで画面を操作する方法を研究しています。制作では、身体で操縦するVRグライダー「SKY HIGH!!!」をチームで開発しました。アルバイト先の塾では、入退室記録を確認するDiscord Botを運用しています。

## 制作・開発経験

### [SKY HIGH!!!（ジュベナイルフライト）](https://github.com/GoNakano/vr-glider-project-summary)

姿勢入力装置にうつ伏せで乗り、身体を傾けてグライダーを操縦するVR作品です。飛んでいくうちに、身体の小さな傾きが、VRの中では機体の大きな傾きとして見えるようになります。研究室のチーム開発で制作しました。

メインゲームシーンでは、仕様を検討し、生成AIに指示してC#コードを書かせました。そのコードをUnityに組み込んで他のメンバーの機能と統合し、Meta Quest 3と姿勢入力装置をつないだ実機で動作を確かめています。不具合が出たときは、原因がUnity・センサー・通信のどこにあるかを切り分けました。メンバーの変更はGitで統合し、SourceTreeの使い方をチームに共有しました。

- チームの発表が、ヒューマンインタフェースシンポジウム2026で優秀プレゼンテーション賞（審査員による選考）を受賞しました（[受賞者一覧](https://jp.his.gr.jp/symposium/award2026/)）。
- 国際会議ACM VRST 2026でデモを展示しました。私はデモ論文の共著者です（[論文](https://doi.org/10.1145/3822517.3849972)）。
- 学内の2つの展示（いばらき×立命館DAY2026、RITSUMEIKAN GLOBAL WEEK 2026）で、合わせて100人以上が体験しました。
- NHK Eテレ「どえらい大学。」の立命館大学の回（2026年12月12日放送）で紹介されました（2分55秒から。[番組ページ](https://www.web.nhk/tv/pl/series-tep-3644RQWL51/ep/GTKEUBZD5G)）。
- [チームの作品紹介ページ](https://gonakano.github.io/vr-glider-project-summary/)（仕組み・論文・受賞）
- [ポートフォリオの紹介ページ](https://gonakano.com/projects/vr-glider/)（私の担当）

ソースコードは研究室で管理しており、公開していません。

### [塾の入退室記録を確認するDiscord Bot](https://github.com/GoNakano/takeda-log-discord-bot)

アルバイト先の塾で使われている、入退室記録を確認するDiscord Botです。Discordで生徒名を入力し、候補から生徒を選ぶと、直近1週間の入退室時刻と滞在時間が表示されます。2026年7月29日から稼働しています。2026年12月時点で、塾の講師全員が使っており、合わせて1日10回以上利用されています。

必要な機能は私が決めました。管理画面からCSVを取得する方式への作り直しと、更新が止まったときの通知も、私が決めた方針です。操作できる場所を、指定したDiscordサーバー内と、管理者とBotの個別メッセージに限ることも、私が決めました。設計・技術の選定・実装・テストは、Claude Code・Codexが担当しました。私はOracle Cloudの無料枠でサーバーを用意し、日々の運用と不具合の切り分けをしています。

- 仕組み：決めた時間帯に、管理画面からのCSV出力をPlaywrightで10分ごとに自動で実行します。取得したCSVは、形式を確かめてから差し替えます。
- [ポートフォリオの紹介ページ](https://gonakano.com/projects/takeda-log-bot/)

### [前方衝突警告・海外インターン](https://github.com/GoNakano/sasken-fcw-internship-summary)

Sasken Technologies（インド・ベンガルール）のインターンで、前方の車両を検出して警告を出すシステムをTI TDA4VM評価ボードで動かすチーム開発に参加しました。担当は、ボード用の開発環境（SDK）の準備、機能の統合、評価ボードでの実行と動作確認です。統合のコード編集はClaude Code・Codexに任せ、ビルドと実機での動作を自分で確かめました。

## AIを使った開発の進め方

複数のAIを役割ごとに使い分けています。コードの多くはAIが書きます。私の役割は、何を作るかを決め、意図どおりに動くかを確かめ、不具合の原因を切り分けることです。

- **Claude Code**：調べもの、設計案づくり、コードの実装と点検を任せています。
- **Codex**：主に点検役です。動作だけでは判断しにくい変更や資料どうしの食い違いを点検してもらい、重要な判断では別の意見も聞きます。
- **Antigravity（Gemini）**：GoogleのAIエージェントのアプリです。公開情報の下調べや、文章の下書きと見直しを頼んでいます。
- **T3 Code・Obsidian**：T3 CodeでAIとの会話を話題ごとにまとめ、Obsidianに決めたことと次にすることを記録しています。

AIの報告だけでは完了にしません。変更箇所と変更後のファイルを確認し、必要に応じてテストを実行して、実機でも動作を確かめます。詳しくは[プロフィール](https://gonakano.com/about/#ai)に書いています。

## 使った技術と学習中の技術

- **VRと機器**：Unity / Meta Quest 3 / ESP32 / TI TDA4VM
- **サーバーと運用**：Oracle Cloud / Linux / systemd / Playwright / Discord Bot（塾のBotの運用で使用、構築はAIが担当）
- **チーム開発**：Git / GitHub / SourceTree
- **言語**：Python（AtCoderで使用） / HTML / CSS / JavaScript（学習中）
- **AIと記録の道具**：Claude Code / Codex / Antigravity（Gemini） / T3 Code / Obsidian
