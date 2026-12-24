<a href="https://gonakano.com"><img src="assets/banner.png" alt="中野 剛。夕方の研究室に、うつ伏せでVRゴーグルを付けた木の人形がいる絵" width="100%"></a>

立命館大学 情報理工学部の4年生です。VRのチーム開発と、足の傾きで画面を操作する研究をしています。使う人が迷わないソフトウェアをつくるエンジニアを目指しています。2027年4月に大学院へ進学する予定です。

**ポートフォリオ：[gonakano.com](https://gonakano.com)**（仕組みを動かして試せます）

## 作ったもの

| | 内容 | 自分の担当 |
|---|---|---|
| **[SKY HIGH!!!](https://gonakano.com/projects/vr-glider/)**<br>研究室のチーム開発 | うつ伏せで乗り、身体を傾けて飛ぶVRグライダー。国際会議ACM VRST 2026で展示し、国内の学会でチームの発表が優秀プレゼンテーション賞を受賞 | ゲームの進行・記録・結果表示の組み込み、Gitでの統合、実機試験 |
| **[塾の入退室記録Bot](https://github.com/GoNakano/takeda-log-discord-bot)**<br>個人・運用中 | 生徒の名前を入れると、直近1週間の入退室時刻と滞在時間が出るDiscord Bot。2026年7月末から塾で動き、講師全員が使用 | 必要な機能と方針の決定、サーバーの用意と運用、不具合の切り分け |
| **[前方衝突警告](https://github.com/GoNakano/sasken-fcw-internship-summary)**<br>インドでのインターン | 前の車に近づくと警告を出すシステム。学生5人で、車載向けの評価ボードで動かした | リーダー、開発環境の準備、Gitでの統合、評価ボードでの動作確認 |

SKY HIGH!!!のソースコードは研究室で管理しており、公開していません。仕組みと論文は[チームの作品紹介ページ](https://gonakano.github.io/vr-glider-project-summary/)にあります。

## 研究

立ったまま正面の画面を見て、足の傾きだけでメニューを選ぶ方法を研究しています。考え方は[ポートフォリオのデモ](https://gonakano.com/research/foot-input/#try)で試せます。大学院では、センサーと機械学習を使って、リハビリの動きにフィードバックを返す研究に取り組む予定です。

## AIを使った開発の進め方

コードの多くはAIが書きます。私は、何を作るかを決め、意図どおりに動くかを確かめ、不具合の原因を切り分けます。

1. 何を作るか、どうなれば完成かを、私が決めます。
2. Claude Codeが、設計の案とコードを作ります。
3. 書いたAIとは別の会社のAI（Gemini、Codex）が、欠点を探す立場で点検します。
4. 直すところを私が決め、変更した箇所とテストの結果、実機の動きを確かめます。

## 使ってきた技術

| 分野 | 技術 | 使ったところ |
|---|---|---|
| VRと機器 | Unity、Meta Quest 3、ESP32、IMU、TI TDA4VM | VRグライダーの開発とインターン。C#は、これから基礎を学びます |
| サーバーと運用 | Oracle Cloud、Linux、systemd、Playwright、Discord Bot | 塾のBot。サーバーの用意と運用は自分、設定と導入の手順づくりはAIが担当 |
| チーム開発 | Git、GitHub、SourceTree | メンバーの変更の統合。使い方もチームに共有 |
| Web | React、TypeScript、Hono | 書籍に沿って家計簿アプリを作り、公開まで経験。一部はAIの助けを借りました |
| 言語 | Python、HTML、CSS、JavaScript | PythonはAtCoderでアルゴリズムを学ぶときに使用。ほかは書籍で学習中 |
