# Ryoma

日本を拠点に、React と Supabase で Web アプリを作っています。
AI を使うときは「モデルに任せる部分」と「プログラムで確かめる部分」を分けて設計することを大事にしています。

## 作ったもの

### [守護神 / shugoshin-logbook](https://github.com/ryoumatsuda0809-cloud/logi-comp)
トラックドライバーが荷主の施設で待たされた時間を、改ざんしにくい形で記録し、待機料の根拠にする Web アプリ。
「端末を信用しない」設計が核です。時刻は DB サーバーが付け、証拠のテーブルは `SECURITY DEFINER` の RPC からしか書けず、署名・提出済みの記録はトリガーで凍結します。
React / Vite / TypeScript / Tailwind / Supabase(Auth・Postgres RLS・Edge Functions)。個人開発で、デモ段階です(実運用はまだ)。
**→ [公開デモ(ログイン不要・架空データ)](https://shugoshin-logbook.vercel.app/demo)**

### [cross-analyst](https://github.com/ryoumatsuda0809-cloud/cross-analyst)
研究論文(PDF)の手法を読み取り、企業の財務データに当てはめて診断レポートを作る Python パイプライン。
LLM にツールを渡さず、各段階で渡す文章をプログラム側で決めます。計算は Python で行い、レポート中の数字がすべてデータに由来することを自動で検査します。データはすべて架空です。

## Knacit で公開しているもの

[Knacit](https://knacit.com) としての公開物は [knacit-cloud](https://github.com/knacit-cloud) にあります。

- [uiux-lab](https://github.com/knacit-cloud/uiux-lab): Web デザインと UI/UX の参考資料集。出典と検証状況を明記しています。
- [knacit-tools](https://github.com/knacit-cloud/knacit-tools): 診断手法(クロス分析)の資料と、統計的に誠実なクロス集計ツール `crosstab`。

## 使っている技術

React / TypeScript / Vite / Tailwind / Supabase(Postgres・RLS) / Python / Vercel

---

仕事の多くは非公開のリポジトリで進めています。
