# STEGANOGRAPHY TOKYO — 運用ドキュメント

本サイト `https://steganography.tokyo/` の構成・更新手順・保守のまとめ。
最終更新: 2026-12（引き継ぎ時点の実機確認に基づく）。

---

## 1. 概要

- **サイト**: STEGANOGRAPHY TOKYO 公式サイト（アーティストグループ）
- **URL**: https://steganography.tokyo/
- **技術**: 素の HTML / CSS のみ。**ビルド工程・依存パッケージ・JavaScript フレームワークなし**。
- **ホスティング**: GitHub Pages（静的配信）。サーバー管理不要。
- **ランニングコスト**: **ドメイン更新料のみ**（お名前.com `.tokyo` 年次更新）。GitHub Pages・HTTPS 証明書は無料。

---

## 2. 構成図

```mermaid
flowchart TD
    V[閲覧者] -->|steganography.tokyo| DNS{お名前.com DNS<br/>01-04.dnsv.jp}
    DNS -->|apex A: 185.199.108-111.153| GHP[GitHub Pages<br/>本体サイト]
    DNS -->|lightning-overwrites A: 45.76.207.118| VPS[VPS・別管理者<br/>Lightning Overwrites 公開ページ]
    GHP --> Site[index / about / artworks / 404]
    Site -->|/blog 転送| BL[blogstr.net]
    Site -->|EVENT| LU[luma.com]
    Site -->|CONTACT| XX[x.com/Stegano_tokyo21]
    Site -->|.well-known/nostr.json| NI[NIP-05 ID<br/>zap@ / _@]
```

更新の流れ:

```mermaid
flowchart LR
    E[ローカルで編集] --> P[git push → main]
    P --> B[GitHub Pages 自動ビルド]
    B --> L[steganography.tokyo に反映]
```

---

## 3. 主要リソース一覧

| 種別 | 値 / 場所 | 管理元 |
|---|---|---|
| ドメイン | `steganography.tokyo` | お名前.com（レジストラ）|
| DNS | ネームサーバー `01〜04.dnsv.jp`（お名前.com の DNSレコード設定）| お名前.com |
| リポジトリ | `oshikawatkm/steganography-tokyo-site`（Public）| GitHub |
| 配信 | GitHub Pages（`main` ブランチ / `/`(root)）| GitHub |
| カスタムドメイン | `steganography.tokyo`（`CNAME` ファイル + Pages設定）| GitHub Pages |
| HTTPS 証明書 | Let's Encrypt（**GitHubが自動発行・自動更新**）| GitHub Pages |
| サブドメイン | `lightning-overwrites.steganography.tokyo` → `45.76.207.118`（VPS）| **別管理者（VPS運用者）** |
| NIP-05 (Nostr) | `/.well-known/nostr.json`（`zap@` / `_@`）| 本リポジトリ |
| ブログ転送 | `/blog` → blogstr のプロフィール | 本リポジトリ（転送のみ）/ blogstr |
| EVENT リンク | Luma イベントページ（外部）| Luma |
| CONTACT リンク | `https://x.com/Stegano_tokyo21`（外部）| X |

---

## 4. リポジトリ構成

```
.
├── index.html            TOP
├── about.html            ABOUT US（本文あり）
├── artworks.html         ART WORKS（TBD）
├── 404.html              Not Found ページ
├── blog.html             /blog 転送ページ（→ blogstr）
├── CNAME                 steganography.tokyo（カスタムドメイン指定・編集しない）
├── favicon.svg
├── .nojekyll             Jekyll 処理をスキップ（.well-known 配信に必須・消さない）
├── .well-known/
│   └── nostr.json        NIP-05 認証ファイル
├── assets/
│   ├── style.css         全ページ共通スタイル
│   └── bg.jpg            背景写真
└── docs/
    ├── OPERATIONS.md         このファイル（運用ドキュメント）
    └── DOMAIN-TRANSFER.md    ドメイン移管手順＋移管後の再公開
```

**メニュー（全ページ共通）**: TOP / ABOUT US / ART WORKS / EVENT(→Luma) / CONTACT(→X)
**カテゴリ表記（非リンクのラベル）**: PHOTOGRAPHY / LIGHTNING / PRINT / BOOKS / TOKYO

---

## 5. 日常の更新手順

> サイトは `main` ブランチに push すると GitHub Pages が自動でビルド・公開します。特別なデプロイ作業は不要です。

```bash
# 1. 取得（初回のみ clone）
git clone https://github.com/oshikawatkm/steganography-tokyo-site.git
cd steganography-tokyo-site

# 2. 編集（HTML/CSS を直接編集）

# 3. ローカル確認（任意）
python3 -m http.server 8000   # → http://localhost:8000

# 4. 反映
git add -A
git commit -m "変更内容"
git push origin main
```

push 後 **1〜2分**でビルドが走り、`https://steganography.tokyo/` に反映されます。ブラウザにキャッシュが残る場合は **⌘/Ctrl+Shift+R**（スーパーリロード）。

ビルド状況の確認:
```bash
gh api repos/oshikawatkm/steganography-tokyo-site/pages/builds/latest --jq '{status, commit, error: .error.message}'
```

---

## 6. よくある変更

- **本文・文言の変更**: 各 `*.html` を直接編集。ABOUT US 本文は `about.html` の `<main class="page">` 内。
- **日本語の改行を綺麗に保つ**: 本文は `word-break: keep-all`（CSS）+ 文節区切りに `<wbr>` を入れている。長い本文を追加するときは、文節の切れ目に `<wbr>` を置くと単語の途中で改行されない。
- **色・余白の調整**: `assets/style.css` 冒頭の `:root` 変数。
- **背景画像の差し替え**: `assets/bg.jpg` を同名で置換。
- **ページ追加**: 既存 `about.html` をコピーし、`<main>` と `<title>`、nav の `aria-current` を調整。全ページの `nav-main` に同じリンクを追加（テンプレート化していないので各ファイルを編集）。
- **EVENT / CONTACT の外部リンク変更**: 全 HTML の該当 `<a href=...>` を変更。
- **`/blog` の転送先変更**: `blog.html` 内の同一 URL（4箇所: canonical / meta refresh / script / 本文リンク）を書き換え。
- **NIP-05 の鍵・名前変更**: `.well-known/nostr.json` を編集。`"_"` が `steganography.tokyo`、他キーが `<名前>@steganography.tokyo`。値は Nostr 公開鍵の **hex**（npub ではない）。

---

## 7. DNS 設定（お名前.com）

ネームサーバーは `01〜04.dnsv.jp`（お名前.com の「DNSレコード設定」で管理）。

**現在のレコード:**

| ホスト名 | TYPE | 値 | 用途 |
|---|---|---|---|
| （空=apex）| A | `185.199.108.153` | GitHub Pages |
| （空=apex）| A | `185.199.109.153` | GitHub Pages |
| （空=apex）| A | `185.199.110.153` | GitHub Pages |
| （空=apex）| A | `185.199.111.153` | GitHub Pages |
| `lightning-overwrites` | A | `45.76.207.118` | VPS（別管理者）|

編集場所: **お名前.com Navi → ドメイン → DNS → DNSレコード設定 → steganography.tokyo**。
注意:
- apex の A 4本は GitHub Pages 用。**消さない・変えない**（消すとサイトが落ちる）。
- 反映確認: `dig +short steganography.tokyo @8.8.8.8`（4つの 185.199.x が返ればOK）。
- お名前.com 側の反映は数分〜数十分かかることがある。

---

## 8. HTTPS 証明書

- Let's Encrypt を **GitHub が自動発行・自動更新**。**手動作業は不要**。
- 現状: 有効（確認日時点で 2027-03-04 まで。更新も自動）。
- 確認:
  ```bash
  curl -sI https://steganography.tokyo/ | head -1          # HTTP/2 200 ならOK
  gh api repos/oshikawatkm/steganography-tokyo-site/pages --jq '.https_enforced'   # true
  ```
- もし証明書が切れる/HTTPSが無効化された場合は「11. トラブルシュート」参照。

---

## 9. 外部依存（本リポジトリの外で管理されるもの）

| 項目 | 内容 | 注意 |
|---|---|---|
| **VPS サブドメイン** | `lightning-overwrites.steganography.tokyo` → `45.76.207.118` | VPS 本体・Webサーバー・そのサブドメインの証明書は**別管理者（VPS運用者）の担当**。本サイトとは独立。DNSのAレコードだけ当方管理。|
| **Nostr 鍵** | NIP-05 は公開鍵(hex)を載せているだけ。**秘密鍵(nsec)はグループが保管**。| nsec はリポジトリに無い。流出厳禁。|
| **blogstr** | `/blog` の転送先。長文記事が未公開だと 404 になる。| 記事公開で有効化。|
| **Luma** | EVENT の転送先イベントページ。| Luma アカウント側で管理。|
| **X** | CONTACT の転送先 `@Stegano_tokyo21`。| X アカウント側で管理。|
| **メール** | 問い合わせ用メール（例 `contact@steganography.tokyo`）は**未設定**。| 導入する場合は MX 等を DNS に追加（本サイトに影響なし）。|

---

## 10. ランニングコスト

- **ドメイン更新料のみ**（お名前.com、`.tokyo`、年次）。更新忘れ＝ドメイン失効なので**自動更新の有効化を推奨**。
- GitHub Pages / HTTPS 証明書: 無料。
- VPS（サブドメイン）費用は別管理者の負担範囲。

---

## 11. トラブルシュート

| 症状 | 原因の切り分け | 対処 |
|---|---|---|
| サイトが開かない | `dig +short steganography.tokyo @8.8.8.8` が 185.199.x を返すか / Pages のビルド状態 | DNS が別IPなら DNS復旧。ビルド失敗なら直近 commit を確認 |
| HTTPS だけ不調 / 証明書エラー | `gh api .../pages --jq '.https_enforced'`、証明書の subject が `steganography.tokyo` か | Pages 設定でカスタムドメインを一旦外して再保存→証明書再発行→Enforce HTTPS を再ON（発行待ちは最大数十分）|
| 変更が反映されない | 直近 commit が main に入っているか / ビルド状態 / ブラウザキャッシュ | push 済みか確認、⌘+Shift+R |
| `/blog` が 404 | 転送先 blogstr が 404（記事未公開）| blogstr に長文記事を公開 |
| サブドメインが見えない | VPS 側の Web/証明書/ファイアウォール | 別管理者（VPS運用者）に連絡。DNS(当方)は `dig +short lightning-overwrites.steganography.tokyo` で確認 |

Pages 設定の参照:
```bash
gh api repos/oshikawatkm/steganography-tokyo-site/pages \
  --jq '{source, cname, https_enforced, status}'
```

---

## 付録: 要点早見

- 編集 → `git push origin main` → 自動反映。それだけ。
- `CNAME` / `.nojekyll` / `.well-known/` は**消さない**。
- apex の A レコード4本（185.199.x）は**触らない**。
- 証明書は**放置でOK**（自動更新）。
- VPS サブドメインは**別管理者**。本サイトとは別物。
