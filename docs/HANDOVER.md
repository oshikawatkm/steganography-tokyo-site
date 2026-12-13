# STEGANOGRAPHY TOKYO — 移管マニュアル

本サイトおよびドメインの管理を、現オーナー（GitHub: `oshikawatkm`）から
**新管理者（GitHub: `mmemeemeee-ops`）** へ引き継ぐための手順。

> このファイルには**パスワード・お名前ID・秘密鍵などの値は書きません**（公開リポジトリに置いても安全な設計）。
> 実際の認証情報は「§5 別途安全に共有するもの」のとおり、**リポジトリ外の安全な手段**で渡します。

---

## 1. 引き継ぎ対象の全体像

```mermaid
flowchart TD
    subgraph 移管対象
      R[GitHub リポジトリ<br/>steganography-tokyo-site]
      D[ドメイン steganography.tokyo<br/>お名前.com]
    end
    subgraph 別途共有が必要
      K[Nostr 秘密鍵 nsec]
      X[X アカウント @Stegano_tokyo21]
      L[Luma アカウント]
      M[将来のメール設定]
    end
    subgraph 別管理者のまま
      VP[VPS 45.76.207.118<br/>lightning-overwrites]
    end
```

移管の柱は **(A) GitHub リポジトリ** と **(B) お名前.com ドメイン＋DNS** の2つ。
VPS サブドメインは**別管理者のまま**（引き継ぎ不要、依存関係として把握だけ）。

---

## 2. 現状のアカウント状況（確認済み）

- リポジトリ `oshikawatkm/steganography-tokyo-site` の**コラボレーターに `mmemeemeee-ops` は登録済み**。
  → つまり新管理者は既に push できる状態。あとは**オーナー権限（設定・Pages・削除・移管）**をどう渡すか。
- ドメインは**お名前.com の現オーナーのアカウント**配下。DNS もそこで管理。

---

## 3. 手順A：GitHub リポジトリの引き継ぎ

目的に応じて2通り。**完全移管なら A-1 を推奨。**

### A-1. リポジトリのオーナーごと移管（推奨）
現オーナー `oshikawatkm` → `mmemeemeee-ops` にリポジトリ所有権を移す。

1. 現オーナーが GitHub でリポジトリ **Settings → General → Danger Zone → Transfer ownership**。
   - 新オーナー名に `mmemeemeee-ops` を入力して実行。
   - （CLI例）`gh api -X POST repos/oshikawatkm/steganography-tokyo-site/transfer -f new_owner=mmemeemeee-ops`
2. `mmemeemeee-ops` 側で**移管を承認**（通知/メールから）。
3. 移管後、`mmemeemeee-ops` が **Settings → Pages** を開き:
   - Source が `main` / `/(root)` になっているか確認
   - **Custom domain** が `steganography.tokyo` のままか確認（`CNAME` ファイルがあるので通常維持）
   - 証明書発行を待って **Enforce HTTPS** が ON か確認（必要なら再設定）
4. 旧 URL（`oshikawatkm.github.io/...`）からの参照が無いことを確認（当サイトはカスタムドメインなので影響小）。

> 注意: 移管でリポジトリは新オーナー配下に移る。Issue・履歴・スター等も引き継がれる。カスタムドメインは `CNAME` により維持されるが、**移管直後に一時的に証明書の再発行**が走ることがある（最大数十分、サイトHTTPは継続）。

### A-2. オーナーは現状のまま、新管理者に Admin 権限を付与（軽い引き継ぎ）
所有権は `oshikawatkm` に残したまま、`mmemeemeee-ops` に管理権限だけ渡す。

1. Settings → Collaborators → `mmemeemeee-ops` の role を **Admin** に変更。
   - （CLI例）`gh api -X PUT repos/oshikawatkm/steganography-tokyo-site/collaborators/mmemeemeee-ops -f permission=admin`
2. これで Pages 設定・ブランチ保護・設定変更が可能に。ただし**リポジトリ削除や再移管は不可**、課金/所有は現オーナーに残る。

**判断**: 本当に手放すなら A-1。暫定・共同運用なら A-2。

---

## 4. 手順B：ドメイン（お名前.com）の引き継ぎ

DNS はお名前.com（`01-04.dnsv.jp`）で管理。ドメインをどう渡すかで3通り。

### B-1. お名前.com アカウント間でドメイン移管（新管理者もお名前.comを使う場合・推奨）
1. 新管理者が**お名前.com アカウントを作成**（または既存）。
2. 現オーナーが **お名前.com の「ドメイン移管（アカウント間）」** 手続きで、対象 `steganography.tokyo` を新管理者アカウントへ移管申請。
3. 新管理者が承認。移管後も**ネームサーバー(dnsv.jp)・DNSレコードは維持**されるのが通常（念のため移管後に DNS レコードを確認）。
4. 新管理者側で**自動更新**を有効化。

### B-2. 別のレジストラへ移管（新管理者が別業者を使う場合）
1. 現オーナーがお名前.comで**ドメインロック解除**し、**AuthCode（認証鍵）**を取得。
2. 新管理者が移管先レジストラで移管申請（AuthCode 入力）。
3. 移管に伴い DNS が切り替わるので、**新レジストラ側で現在のレコードを再設定**（§6 の「移管後に必ず確認」参照）。登録者情報(WHOIS)も新管理者へ。

### B-3. お名前.com アカウントごと譲渡（最も簡単・限定的に推奨）
- 現オーナーのお名前.com ログインを新管理者へ引き継ぐ。**ただし同アカウントに他ドメインが無い場合のみ**（他の資産も一緒に渡ってしまうため）。
- 渡した後は**パスワード変更・連絡先(メール/電話)変更・2段階認証の再設定**を新管理者が行う。

**判断**: 新管理者がお名前.comを使う → B-1。別業者希望 → B-2。このドメイン専用アカウントなら B-3 が最短。

---

## 5. 別途安全に共有するもの（値はここに書かない）

リポジトリやドキュメントに**書かず**、パスワードマネージャ共有・対面・暗号化メッセージ等で渡す。

- [ ] **お名前.com** のログイン（お名前ID / パスワード / 2段階認証）※B-3の場合。B-1/B-2なら AuthCode・移管承認のやりとり
- [ ] **GitHub** — 新管理者は自分のアカウント `mmemeemeee-ops` を使うので資格情報の受け渡しは不要。移管/権限付与の承認のみ
- [ ] **Nostr 秘密鍵（nsec）** — サイトには公開鍵(hex)のみ。グループの鍵管理者が安全に保管・共有。**流出厳禁**
- [ ] **X アカウント** `@Stegano_tokyo21` のログイン（CONTACT 先）
- [ ] **Luma アカウント**（EVENT 先イベントの管理）
- [ ] **blogstr / Nostr クライアント**のアカウント（ブログ公開に使うもの）
- [ ] **VPS 運用者の連絡先**（`lightning-overwrites` サブドメインの担当者）
- [ ] 将来 **メール**（`contact@steganography.tokyo` 等）を作る場合のサービスの認証情報

---

## 6. 移管後の確認チェックリスト

新管理者側で、移管完了後に以下を確認:

```bash
# サイトが生きているか（HTTPS 200）
curl -sI https://steganography.tokyo/ | head -1

# apex が GitHub Pages を指しているか（185.199.x が4つ）
dig +short steganography.tokyo @8.8.8.8

# サブドメイン(VPS)が維持されているか
dig +short lightning-overwrites.steganography.tokyo @8.8.8.8   # 45.76.207.118

# Pages 設定（新オーナー配下で）
gh api repos/mmemeemeee-ops/steganography-tokyo-site/pages \
  --jq '{source, cname, https_enforced, status}'
```

- [ ] サイトが HTTPS で表示される
- [ ] Pages のオーナー/Source/カスタムドメイン/Enforce HTTPS が正しい
- [ ] DNS レコード（apex A ×4、subdomain A）が移管前と同じ
- [ ] 新管理者がリポジトリを編集・push できる（A-1 ならオーナー、A-2 なら Admin）
- [ ] ドメインの**自動更新**が新管理者アカウントで有効
- [ ] 旧オーナーの権限を外す場合は、落ち着いてから Collaborator / アカウント権限を整理

---

## 7. 注意点・ハマりどころ

- **`CNAME` ファイルは消さない**。これがカスタムドメインを保持している。リポジトリ移管後も維持される。
- **`.nojekyll` と `.well-known/` を消さない**。消すと NIP-05 (`nostr.json`) が配信されなくなる。
- リポジトリ移管直後は**証明書が一時再発行**されることがある（HTTP は継続、HTTPS は数十分で回復）。慌てて設定を触らない。
- **apex A レコード4本（185.199.x）を変更しない**。変えるとサイトが落ちる。
- **VPS サブドメイン**は別管理者の領域。移管に含めない。DNS の A レコードだけ当方（ドメイン管理者）が保持しているので、担当者が変わる場合は連絡経路を引き継ぐ。
- ドメインを別レジストラへ移すと（B-2）**DNS は自動では引き継がれない**。移管先で §3 のレコードを再入力すること。
- 詳しい日常運用は [OPERATIONS.md](OPERATIONS.md) を参照。

---

## 8. 引き継ぎ完了の目安

1. リポジトリ: `mmemeemeee-ops` がオーナー（または Admin）として設定変更・公開できる
2. ドメイン: `mmemeemeee-ops` のアカウントで更新・DNS 編集ができる
3. サイト: HTTPS で正常表示、DNS・証明書に変化なし
4. 外部アカウント（Nostr鍵・X・Luma・VPS連絡先）の受け渡し完了
5. 旧オーナーの不要な権限を整理

以上が完了すれば移管完了。
