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

<table>
<tr><th>分野</th><th>技術</th><th>使ったところ</th></tr>
<tr>
<td>VRと機器</td>
<td nowrap>
<img src="assets/icons/unity.svg" width="16" height="16" align="absmiddle" alt=""> Unity<br>
<img src="assets/icons/meta-quest-3.svg" width="16" height="16" align="absmiddle" alt=""> Meta Quest 3<br>
<img src="assets/icons/esp32.svg" width="16" height="16" align="absmiddle" alt=""> ESP32<br>
<img src="assets/icons/imu.svg" width="16" height="16" align="absmiddle" alt=""> IMU<br>
<img src="assets/icons/ti-tda4vm.svg" width="16" height="16" align="absmiddle" alt=""> TI TDA4VM
</td>
<td>VRグライダーの開発とインターン</td>
</tr>
<tr>
<td>サーバーと運用</td>
<td nowrap>
<img src="assets/icons/oracle-cloud.svg" width="16" height="16" align="absmiddle" alt=""> Oracle Cloud<br>
<img src="assets/icons/linux.svg" width="16" height="16" align="absmiddle" alt=""> Linux<br>
<img src="assets/icons/systemd.svg" width="16" height="16" align="absmiddle" alt=""> systemd<br>
<img src="assets/icons/playwright.svg" width="16" height="16" align="absmiddle" alt=""> Playwright<br>
<img src="assets/icons/discord-bot.svg" width="16" height="16" align="absmiddle" alt=""> Discord Bot
</td>
<td>塾のBot。サーバーの用意と運用は自分、設定と導入の手順づくりはAIが担当</td>
</tr>
<tr>
<td>チーム開発</td>
<td nowrap>
<img src="assets/icons/git.svg" width="16" height="16" align="absmiddle" alt=""> Git<br>
<img src="assets/icons/github.svg" width="16" height="16" align="absmiddle" alt=""> GitHub<br>
<img src="assets/icons/sourcetree.svg" width="16" height="16" align="absmiddle" alt=""> SourceTree
</td>
<td>メンバーの変更の統合。使い方もチームに共有</td>
</tr>
<tr>
<td>Web</td>
<td nowrap>
<img src="assets/icons/react.svg" width="16" height="16" align="absmiddle" alt=""> React<br>
<img src="assets/icons/typescript.svg" width="16" height="16" align="absmiddle" alt=""> TypeScript<br>
<img src="assets/icons/hono.svg" width="16" height="16" align="absmiddle" alt=""> Hono
</td>
<td>書籍に沿って家計簿アプリを作り、公開まで経験。一部はAIの助けを借りました</td>
</tr>
<tr>
<td>言語</td>
<td nowrap>
<img src="assets/icons/python.svg" width="16" height="16" align="absmiddle" alt=""> Python<br>
<img src="assets/icons/html.svg" width="16" height="16" align="absmiddle" alt=""> HTML<br>
<img src="assets/icons/css.svg" width="16" height="16" align="absmiddle" alt=""> CSS<br>
<img src="assets/icons/javascript.svg" width="16" height="16" align="absmiddle" alt=""> JavaScript
</td>
<td>PythonはAtCoderでアルゴリズムを学ぶときに使用。ほかは書籍で学習中</td>
</tr>
</table>
