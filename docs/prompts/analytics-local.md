# ローカル用プロンプト: Search Console と GA4 で cinemind.jp を分析する

以下をそのままローカルの Claude Code に渡す。

---

cinemind.jp（映画ガイドサイト、自己ホスト WordPress）を、Google Search Console と Google アナリティクス（GA4）のデータで分析してください。目的は**収益化の判断材料**を作ることです。

## 最初に読む
- `CLAUDE.md`（やりとりのルール。敬語・短く・結論から）
- `reports/日本の映画サイト集客と収益化.md`（収益の柱は記事末尾からのVOD無料トライアル送客。Disney+ と U-NEXT はクローズド案件、Netflix はアフィリエイトなし）
- `docs/gsc/analysis-2026-11-17.md` と `docs/gsc/proposals-2026-11-17.md`（前回の分析。11/17時点: 表示 1日100前後、CTR 0.83%、平均順位 8.8、モバイル87%）
- `docs/board.md`、`docs/seo-plan.md`

## 注意
- 対象は **cinemind.jp だけ**。Google Drive や GA には「ITの教科書（nwtextbook.jp）」の別サイトのデータもあるので、プロパティ・URLを必ず確認する
- **読み取りだけ**。WordPress への書き込み、Search Console・GA の設定変更はしない
- 環境変数の値（WP_USER / WP_APP_PASSWORD など）は出力・保存しない

## 分析すること（期間: 直近3か月。比較できるものは前の期間と比べる）
1. **全体の推移**: 表示回数・クリック・CTR・平均順位を週ごとに。12/18『アベンジャーズ／ドゥームズデイ』公開前後で何が変わったか
2. **ページ別**: 表示・クリック・CTR・順位の上位30本。とくに 11/17 に title を書き直した11本（ironman2, hulk1, captain2, ironman3, ironman1, ultron, antman2, captain1, infinitywar, civilwar, guardians2）の前後比較
3. **検索語**: 表示が多いのにクリックが少ない語（title・meta を直す候補）、順位 8〜20位の語（あと少しで上がる候補）、まだ記事がない疑問（新記事の候補）
4. **GA4**: ランディングページ別のユーザー・エンゲージメント時間・次に見たページ。流入元（検索エンジン別、SNS、AI経由など）、デバイス
5. **収益につながるか**: 人が来ているページのうち、扱っている作品が**アフィリエイトのあるVOD（DMM TV、Hulu、ABEMA、Amazon など）で配信されている**もの。Disney+ 独占の MCU 作品は導線が作れない前提で分けて考える。配信状況は断定せず、確認が要るものは「要確認」にする

## 参考（クラウド側で取れた Jetpack の数字、2027-01-01時点）
- 週の閲覧: 10月は週10前後 → 12/14週 79、12/21週 97、12/28週 48（途中）
- 30日の閲覧上位: mcu-order 76、dune3-prep 52、doomsday-prep 23、トップ 16、guardians2 13、captain4 10、ultron 8
- 30日の流入: 検索 188（Yahoo 68、Google 65、Bing 52）、直接 64
- Jetpack はボットや数え方が GA と違うので、あくまで目安

## 納品
- `docs/gsc/analysis-2027-01.md` に、結論を先に書いた分析レポート（表を使う。数字には期間を書く）
- 最後に**次にやること**を優先順位つきで3〜5個（例: VOD導線を置くページ、title を直すページ、新しく書く記事、統合・noindex の候補）
- ユーザーへの報告は数行。git commit してよいが、WordPress には触らない
