# STEGANOGRAPHY TOKYO — DNS を Cloudflare へ移す手順（＋公開維持/再公開）

サイト（GitHub リポジトリ）の管理は新管理者 `mmemeemeee-ops` へ移管済み。
残作業は **ドメイン `steganography.tokyo` の DNS を Cloudflare に移すこと**（登録はお名前.comのまま）と、**移行後の公開維持/再公開**。

新管理者は **Cloudflare** を使うと決定。「Cloudflare にする」には2段階あり、分けて考えます。

| レイヤー | 内容 | `.tokyo` | 本手順 |
|---|---|---|---|
| **DNS を Cloudflare に** | ドメインはお名前.com登録のまま、**ネームサーバーだけ Cloudflare** に向けて DNS を Cloudflare で管理 | ✅ 可能 | **これを行う**（§2）|
| レジストラ移管 | ドメイン登録自体を Cloudflare Registrar へ | ❌ **非対応（確認済み）** | 行わない（§4）|

> **確認済み: Cloudflare Registrar は `.tokyo` に対応していません**（Cloudflare 公式 [TLD policies](https://www.cloudflare.com/tld-policies) の対応TLD一覧に `tokyo` は無く、coming soon にも無い。2026-12 時点）。
> したがって **ドメイン登録はお名前.comのまま**にし、**DNS（ネームサーバー）だけ Cloudflare に向ける**構成にします。これで Cloudflare で DNS を管理でき、サイト運用に支障はありません。

```mermaid
flowchart LR
  A[Cloudflareにサイト追加<br/>steganography.tokyo] --> B[DNSレコードを登録<br/>※GitHub用A×4は Grey/DNS only]
  B --> C[お名前.comで<br/>ネームサーバーをCloudflareへ変更]
  C --> D[Cloudflareがゾーン有効化]
  D --> E[サイト公開を維持]
```

---

## 1. 現在の DNS（Cloudflare に移すレコード）

ネームサーバー: 現在 `01〜04.dnsv.jp`（お名前.com）→ これを Cloudflare に変える。

| ホスト名 | TYPE | 値 | Cloudflare の Proxy | 用途 |
|---|---|---|---|---|
| `steganography.tokyo`（apex / `@`）| A | `185.199.108.153` | **DNS only（グレー）** | GitHub Pages |
| `steganography.tokyo`（apex / `@`）| A | `185.199.109.153` | **DNS only（グレー）** | GitHub Pages |
| `steganography.tokyo`（apex / `@`）| A | `185.199.110.153` | **DNS only（グレー）** | GitHub Pages |
| `steganography.tokyo`（apex / `@`）| A | `185.199.111.153` | **DNS only（グレー）** | GitHub Pages |
| `lightning-overwrites` | A | `45.76.207.118` | **DNS only（グレー）** | VPS（別管理者）|

> **Proxy は必ず「DNS only（グレーの雲）」にする。** オレンジ（プロキシ）にすると、GitHub Pages / VPS がそれぞれ持つ HTTPS 証明書と Cloudflare のプロキシが二重になり、証明書エラーやリダイレクトループの原因になる。まずはグレーで「今と同じ挙動」にするのが安全。

---

## 2. 手順：DNS を Cloudflare に移す（必須）

### 新管理者（mmemeemeee-ops）側
1. **Cloudflare アカウント作成**（Free プランでOK）。
2. ダッシュボードで **「Add a site（サイトを追加）」→ `steganography.tokyo`** を入力し、**Free** を選択。
3. Cloudflare が既存 DNS を自動スキャンして取り込む。**§1 の5本が入っているか必ず確認**し、足りなければ手動追加。
   - 全て **Proxy status = DNS only（グレー）** にする。
4. Cloudflare が割り当てる **2つのネームサーバー**（例 `xxx.ns.cloudflare.com` / `yyy.ns.cloudflare.com`）を控える。

### 現オーナー（お名前.com 側）＝ネームサーバー変更
5. **お名前.com Navi → ネームサーバーの設定 → ネームサーバーの変更** で、`steganography.tokyo` のネームサーバーを
   **「その他のネームサーバーを利用」**にして、手順4の **Cloudflare の2つ**に置き換える（`01-04.dnsv.jp` を削除）。
6. 保存。レジストリへの反映は数分〜数時間（最大72h）。

### 反映確認
7. Cloudflare がゾーンを **Active** にすると通知が来る。確認:
   ```bash
   dig steganography.tokyo NS +short            # *.ns.cloudflare.com が返る
   dig +short steganography.tokyo @8.8.8.8       # 185.199.x ×4（GitHub）
   dig +short lightning-overwrites.steganography.tokyo @8.8.8.8   # 45.76.207.118
   ```

> ネームサーバーを Cloudflare に向けた時点で、**お名前.com 側（dnsv.jp）の DNSレコード設定は使われなくなる**。以後 DNS は Cloudflare で管理する。

---

## 3. 移管後：サイト公開を維持／確認する

DNS レコード（§1）が Cloudflare 上で正しく（グレーで）設定されていれば、**サイトは止まらず公開が維持**されます。GitHub Pages 側の再設定は基本不要。

```bash
curl -sI https://steganography.tokyo/ | head -1    # HTTP/2 200
```

- GitHub Pages のカスタムドメイン（`steganography.tokyo`）と証明書は、apex が GitHub の IP を指している限り**そのまま有効**（Let's Encrypt 自動更新も継続）。
- 念のため GitHub（`mmemeemeee-ops/steganography-tokyo-site` → Settings → Pages）で **Custom domain = steganography.tokyo**、**Enforce HTTPS = ON** を確認。

### 万一、証明書が不調になった場合のリセット
DNS は正しいのに HTTPS 証明書が出ない/壊れた時は、GitHub 側でカスタムドメインをリセット:
- リポジトリの **`CNAME` ファイルを一度削除してコミット → ビルド完了を待つ → `CNAME` を `steganography.tokyo` の内容で再追加してコミット**。これで証明書が再発行される（数分〜最大数十分）。その後 Enforce HTTPS を ON。

### （参考）Cloudflare プロキシを使いたくなったら
将来 apex をオレンジ（プロキシ）にする場合は、**Cloudflare の SSL/TLS モードを「Full」以上**にし、GitHub Pages の Enforce HTTPS を ON にしておくこと。設定を誤ると証明書エラーやループになるため、**当面はグレー（DNS only）推奨**。

---

## 4. レジストラ移管について（結論: 行わない）

**Cloudflare Registrar は `.tokyo` に対応していない**ことを確認済み（§冒頭の表を参照）。
そのため **ドメイン登録を Cloudflare に移すことはできません**。登録は **お名前.com のまま**にします。

- 登録がお名前.com、DNS が Cloudflare、という構成で問題なく運用できます（§2・§3）。
- ドメインの**更新・自動更新の管理はお名前.com側**で継続（更新料もお名前.com）。現オーナーが引き続き支払う場合はその旨を新管理者と取り決める。アカウント自体の引き継ぎが必要なら別途相談。
- 将来 Cloudflare が `.tokyo` に対応したら、その時点で移管を検討すればよい（必須ではない）。
- どうしても「お名前.com以外のレジストラ」に移したい場合は、`.tokyo` 対応の別レジストラ（例: Porkbun 等）を選ぶことになるが、Cloudflare Registrar は選べない。

---

## 5. 移管後の確認チェックリスト

```bash
# ネームサーバーが Cloudflare
dig steganography.tokyo NS +short

# apex が GitHub Pages（185.199.x ×4）
dig +short steganography.tokyo @8.8.8.8

# サブドメイン(VPS)維持
dig +short lightning-overwrites.steganography.tokyo @8.8.8.8   # 45.76.207.118

# サイト（HTTPS 200）
curl -sI https://steganography.tokyo/ | head -1
```

- [ ] ネームサーバーが `*.ns.cloudflare.com` になった
- [ ] Cloudflare 上に §1 の5本があり、**すべて DNS only（グレー）**
- [ ] apex A×4（GitHub）、subdomain A（VPS）が移行後も解決する
- [ ] サイトが HTTPS で表示（GitHub Pages のカスタムドメイン/Enforce HTTPS 有効）
- [ ] ドメイン登録はお名前.comのまま・**自動更新 ON**（.tokyoはCloudflare Registrar非対応のため移管しない）
- [ ] 不要になった お名前.com 側 DNS レコードは放置でOK（NSがCloudflareなら参照されない）

---

## 6. 注意点

- **GitHub Pages / VPS のレコードは「DNS only（グレー）」**。オレンジ（プロキシ）にしない（まずは）。
- **ネームサーバーの変更は「お名前.com」側**で行う（登録はお名前.comのままのため）。Cloudflare はネームサーバーを提供するだけ。
- **登録はお名前.comのまま・DNSだけCloudflare**（`.tokyo` はCloudflare Registrar非対応）。この構成でCloudflare運用は成立する。
- **`lightning-overwrites`（VPS）レコードを忘れず Cloudflare に入れる**（別管理者のサブドメイン）。
- リポジトリ内の **`CNAME` / `.nojekyll` / `.well-known/`** は消さない。
- （おまけ）DNS が Cloudflare になると、将来 **問い合わせメール転送（Cloudflare Email Routing・無料）** も同じ画面で設定できる。
- 日常運用は [OPERATIONS.md](OPERATIONS.md) を参照。
