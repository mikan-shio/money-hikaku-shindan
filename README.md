# マネー比較診断（Netlify用雛形）

- Next.js 14（静的エクスポート） + Tailwind
- 比較表・2分診断・詳細・初心者向けFAQを同一ページ内に実装（静的配信で高速）
- Netlify 無料プランで商用利用OK（アフィリエイト可）

## 開発
```bash
npm install
npm run dev
```

## ビルド（Netlify）
- Build command: `npm run build`
- Publish directory: `out`
- `netlify.toml` に設定済み

## 置き換えポイント
- `pages/index.js` 内の `BROKERS` データで各社リンク・画像・特典を差し替え
- 画像は `public/img/` に追加可
- GA4 を使う場合は `window.gtag` を埋め込み（`_document.js` などで測定IDを入れる）

## 注意
- 表示の数値はデモ。実際の条件は必ず公式で確認し、更新日と出典を明記してください。
