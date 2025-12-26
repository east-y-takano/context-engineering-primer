# バーコード読み取りアプリ

書籍のバーコード画像からISBNを読み取り、OpenBD APIを使って書籍情報を表示するウェブアプリケーションです。

## 技術スタック

- React + TypeScript
- Vite
- @ericblade/quagga2（バーコード読み取り）
- OpenBD API（書籍情報取得）
- Vitest + Testing Library（テスト）

## セットアップ

```bash
npm install
```

## 開発

```bash
npm run dev
```

ブラウザで http://localhost:5173 を開きます。

## テスト

```bash
npm run test
```

## ビルド

```bash
npm run build
```

## 型チェック

```bash
npm run type-check
```

## ディレクトリ構成

```
src/
├── components/   # Reactコンポーネント
├── services/     # API連携等のサービス層
├── types/        # TypeScript型定義
├── hooks/        # カスタムフック
├── test/         # テスト設定
├── App.tsx       # メインアプリコンポーネント
├── App.css       # アプリスタイル
├── main.tsx      # エントリーポイント
└── index.css     # グローバルスタイル
```
