# 中野 剛 (Go Nakano)

🌐 **Portfolio:** [gonakano.com](https://gonakano.com)

立命館大学 情報理工学部 実世界情報コースのB4です。足の動きで画面を操作する方法を研究しています。制作では、身体で操縦するVRグライダー「SKY HIGH!!!」をチームで開発しました。

## 制作・開発経験

### [SKY HIGH!!!（ジュベナイルフライト）](https://github.com/GoNakano/vr-glider-project-summary)

姿勢入力装置にうつ伏せで乗り、身体を傾けてグライダーを操縦するVR作品です。飛んでいくうちに、身体の小さな傾きが、VRの中では機体の大きな傾きとして見えるようになります。研究室のチーム開発で制作しました。

メインゲームシーンでは、仕様を検討し、生成AIに指示してC#コードを書かせました。そのコードをUnityに組み込んで他のメンバーの機能と統合し、Meta Quest 3と姿勢入力装置をつないだ実機で動作を確かめています。不具合が出たときは、原因がUnity・センサー・通信のどこにあるかを切り分けました。

- チームの発表が、ヒューマンインタフェースシンポジウム2026で優秀プレゼンテーション賞（審査員による選考）を受賞（[受賞者一覧](https://jp.his.gr.jp/symposium/award2026/)）
- 国際会議 ACM VRST 2026でデモ展示（デモ論文の共著者、[論文](https://doi.org/10.1145/3822517.3849972)）
- 学内の2つの展示（いばらき×立命館DAY2026、RITSUMEIKAN GLOBAL WEEK 2026）で、合わせて100人以上が体験
- NHK Eテレ「どえらい大学。」で紹介予定（2026年12月12日・土 20:30〜21:00）
- チームの作品紹介ページ（仕組み・論文・受賞）：[gonakano.github.io/vr-glider-project-summary/](https://gonakano.github.io/vr-glider-project-summary/)
- ポートフォリオの紹介ページ（中野の担当）：[gonakano.com/projects/vr-glider/](https://gonakano.com/projects/vr-glider/)

研究室のPrivateプロジェクトのため、ソースコードは公開していません。

### [前方衝突警告・海外インターン](https://github.com/GoNakano/sasken-fcw-internship-summary)

Sasken Technologies（インド・ベンガルール）のインターンで、前方の車両を検出して警告を出すシステムをTI TDA4VM評価ボードで動かすチーム開発に参加しました。SDKのセットアップ、機能の統合、評価ボードでの実行と動作確認を担当しました。統合のコード編集はClaude Code・Codexに任せ、ビルドと実機での確認を自分で行いました。

## AIを使った開発の進め方

Claude CodeやCodexを日常的に使っています。コードの多くはAIに書かせ、自分は何を作るかを決め、要件どおりに動くかを実際に確かめ、不具合の原因を切り分けています。AIが書いたコードを自分で説明できるように、読み直しと基礎の学習を続けています。

## 使った技術・開発ツール

Unity、Meta Quest 3、ESP32、TI TDA4VM、Python、C、Git / GitHub、SourceTree、Claude Code、Codex。HTML / CSS / JavaScriptは学習中です。
