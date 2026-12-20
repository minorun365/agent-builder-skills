---
name: kb-demo-app-auth
description: デモアプリ・Webアプリの Cognito 認証のおすすめ構成。「Googleで続ける」か「メール（コードで登録し、ふだんはパスキー必須。パスワードなし）」の2経路をCDKとフロントでどう組むか、パスキーが動かない設定の罠、Google client secret の置き場、ログイン画面のUX規約、組織の中だけで使うデモの公開範囲、Googleの同意画面に出るアプリ名の扱い。新しくデモアプリを作るとき、既存アプリの認証を作り直すとき、パスキーやGoogleログインが動かないときに読む。
user-invocable: true
---

# デモアプリの Cognito 認証（おすすめ構成）

デモアプリや Web アプリにログインを付けるときは、特に指定がなければ「Googleで続ける」か、メール（コードで登録し、ふだんはパスキー必須）の構成にし、パスワードは使わない。ログインを付けない作り（誰でも使える）は選んでよいが、メールのコードだけで毎回入れる形は作らない。受信箱を開ける人なら誰でも入れて、2つ目の確認の手段にならないためだ。

動く実物は [minorun365/marp-agent](https://github.com/minorun365/marp-agent) にあるので、迷ったら実物を読む。設計の背景は同リポジトリの `docs/authentication-options.md` に書いてある。

| ファイル | 中身 |
|---|---|
| `infra/lib/auth-stack.ts` | User Pool / App Client / Google IdP / Cognito ドメイン |
| `src/components/Auth/AuthScreen.tsx` | ログイン画面（326行、移植元） |
| `src/components/Auth/AuthScreen.css` | 同スタイル |
| `infra/lambda/auth/google-idp-manager/handler.ts` | Google IdP を作るカスタムリソース |
| `infra/lambda/auth/google-link/handler.ts` | preSignUp で既存メールユーザーへ Google を連携 |
| `infra/lambda/auth/custom-message/handler.ts` | 確認コードとログインのコードのメールを日本語にする |

---

## 0. 組織の中だけで使うデモの公開範囲

社員だけが使うデモは、特に指定がなければ「画面は組織の出口 IP からだけ開ける」と「自己登録は組織のメールのドメインだけ」の2つを最初から組む。IP 制限が無く誰でも自己登録できるデモは、URL を知った外部の人に、組織が費用を払う生成 AI を使われてしまう。

- 画面：CloudFront の `webAclId` に、組織の出口 IP だけを許す Web ACL を指定する。Web ACL は1つごとに月額がかかるので、同じアカウントのデモで1つを共用し、デモごとに作らない。
- 登録：User Pool に PreSignUp のトリガーを足し、メールのドメインが許可リストに無ければ例外を投げる。Google 経由の初回ログインも `PreSignUp_ExternalProvider` で同じトリガーを通る。インラインの Lambda（`Code.fromInline`）で書けば束ねる手間が無い。
- 外部の人に触ってもらうデモだけ、この既定を外して公開範囲を決める。
- 機密や実データを入れずに作ったデモは、組織の出口 IP から開いた人をログインなしで通してよい。登録の手間が無いほうが、組織の人に気軽に触ってもらえる。ただし画面だけでなく、ブラウザから直接呼ぶ API（AgentCore Runtime のように Web ACL の外にある入口）も組織の中からの利用に限る必要がある。同じ CloudFront の裏に `/api/guest-token` を置き、その先の Lambda（関数 URL は IAM 認証にし、CloudFront の OAC からだけ呼べるようにする）が Cognito のクライアント認証で短命のゲスト用トークンを返す。API 側は `client_id` とスコープでゲストを見分けて通し、パスキーのログインはトークンが取れないときの予備に残す。実データを扱うデモはこの対象にせず、下のログインを付ける。
- ログインなしで通すデモでも、利用者が作ったデータ（登録した行・履歴・会話・アップロード）は作った人の画面にだけ出し、消す・戻す操作もその人の分だけを対象にする。ゲスト用のトークンには人を表す ID が無いので、何もしないと全員が1つの置き場を共有し、ほかの人の登録が見え、誰かのリセットで全員分が消える。画面がブラウザごとの ID（`crypto.randomUUID()` を localStorage に保存）を毎回送り、API は形を検査してから保存する行に持ち主として付け、読む・消すをその持ち主で絞る。全員に見せる見本のデータだけ持ち主なしにする。全員の登録を1つの画面に並べたいときは、分けたうえで、並べ方を依頼者と決める。
- IP で絞る Web ACL は、Slack や X がリンクのカードを作るためのクローラーも 403 で止めるので、URL を貼ってもカードが出ない。クローラーの User-Agent で、かつ自分のホストへの `/`・OGP 画像・`robots.txt`・ファビコンのパスだけを通す規則を足し、JS と API のパスは通さない。`X-Robots-Tag` は `noindex, nofollow, noarchive` にし、OGP 画像だけ `Cache-Control: public, max-age=3600` を付ける。URL を人に渡すデモは、最初のデプロイの時点でここまで揃える。

## 1. 利用者から見た形

| 経路 | 初回 | 2回目以降 |
|---|---|---|
| Google | 「Googleで続ける」で登録とログインが同時に終わる | Google |
| メール | メールアドレスで登録し、確認コードで入った直後にパスキーを登録 | パスキー（顔・指紋・PIN）。端末を替えたらメールのコードから登録し直す |

- パスワードは使わない方針とし、画面に入力欄を置かず、App Client にもパスワードの経路を開けない（下の CDK）。
- メールのコードは Cognito 標準メールで送る。上限は AWS アカウントあたり1日50通で、使うのは登録と端末の追加のときだけなので、デモ規模なら収まる。上限に近づいたら SES の本番利用申請を検討する。
- メール経路はパスキー必須にする。メールのコードは最初の登録と端末の追加にだけ使う（下の「パスキー必須の組み方」）。
- Google 利用者は本人確認を Google 側が担当しているため、パスキー登録を案内しない。

## 2. ログイン画面のUX規約

1画面目は「Googleで続ける」と、メールアドレス入力および「メールで続ける」の2択に絞る。

メールを入力した次の画面では、「パスキーでログイン」（主）と、メールのコードで登録する従のボタンを常に並べて出す。従のボタンの文言は「はじめての方・端末を替えた方」とし、ふだんの入り方に見せない。存在しないアドレスでも Cognito は同じ応答を返すため、コードが来ない人への案内（登録し直しなど）はコード入力の画面に置く。

> パスキー登録の有無で画面を出し分けない。出し分けると「そのメールアドレスが登録済みか」を第三者へ教えることになる。同じ理由で、存在しないアドレスも認証失敗も表示は「メールアドレスまたは認証情報を確認してください。」に統一し、Cognito 側も `preventUserExistenceErrors: true` にする。

メールのコードで入った利用者には、その場でパスキーの登録画面を出し、「あとで」は置かない。登録したら一度サインアウトし、そのパスキーで入り直してもらう。API はパスキーで入るまで中身を返さない（下の「パスキー必須の組み方」）ので、登録を飛ばされても使えない。ログイン画面を自作するときも、Cognito のマネージドログイン（Hosted UI）に任せるときも同じ扱いで、最初の実装から組み込む。

- メインの画面は変えず、ヘッダーかメニューに「パスキー」を1つ置き、自分のパスキーの一覧・削除・この端末の追加（`listWebAuthnCredentials`・`deleteWebAuthnCredential`・`associateWebAuthnCredential`）をまとめる
- 端末を替えた人も、メールのコードから同じ流れで何度でも自分で登録できる

### パスキー必須の組み方

- 画面の API：アクセストークンの `amr` に `swk`（端末のパスキー）か `hwk`（セキュリティキー）が無ければ `403 {"error":"passkey_required"}` を返し、画面はそれを受けて登録画面へ回す。判定は全部のルートが通る共通の処理に置く。User Pool の MFA は OFF のまま（ON にするとメールのコードを1つ目の手段に使えなくなる）
- Google で入った人は Google 側の本人確認に任せる経路なので、Google 経由のトークン（アクセストークンの `username` が User Pool の Google の IdP 名で始まる、`cognito:groups` に `<pool>_Google` がある）をパスキーと同じく通す。最初に組むときに、実トークンにどの値が載るかを確かめてから判定を書く
- 本番画面をエージェントが確かめる確認用アカウント（下の「改修後の本番画面は…」）はパスワードで入るので `amr` が `pwd` になる。`pwd` を通すのは、トークンの `sub` が設定で渡した確認用アカウントの sub と一致するときだけにし、値が空なら誰も通さない
- User Pool は `passkeyUserVerification: REQUIRED` にし、`deletionProtection` を有効にする
- デプロイの前に、本番の実トークンに `amr` が載るかを確認用アカウントで確かめる。載らないまま出すと全員が 403 になる

### マネージドログインでパスキーの登録画面を出す

マネージドログインは、パスキーの登録画面を自分からはほとんど出さない。登録を勧めるのは利用者が自分で新規登録した瞬間だけで、管理者が作ったユーザーや既存ユーザーには何も出ない（AWS 公式ドキュメントに記載）。そのため、次の処理をアプリ側で組む。

- App Client のスコープに `aws.cognito.signin.user.admin`（CDK では `OAuthScope.COGNITO_ADMIN`）を足し、認可要求でも求める
- コードをトークンに替えた直後、本人のアクセストークンで `ListWebAuthnCredentials` を呼び、0件なら登録画面へ送る。IAM の権限は要らない。数えられなかったときも登録画面へ送り、API の 403 を受けたときも同じ画面へ回す
- 「登録」を押されたら `https://<Cognitoドメイン>/passkeys/add?client_id=…&redirect_uri=…` へ送る。`response_type` や `state`、PKCE も付けられ、登録後はコードつきで戻る
- Cognito 側のログインは1時間で切れる。切れていると登録画面を出さずに `redirect_uri?result=invalid_session` へ戻るため、受けたらログインし直してから登録画面へ送る

## 3. CDK（User Pool）

パスキーとメールのコードは、設定が1つでも欠けるとエラーが出ないまま使えなくなる。次の5点をまとめて入れる。

```ts
this.userPool = new cognito.UserPool(this, 'UserPool', {
  featurePlan: cognito.FeaturePlan.ESSENTIALS,   // ① LITE ではパスキーを使えない
  mfa: cognito.Mfa.OFF,                          // ② 明示しないとOPTIONALへ補完されることがある
  selfSignUpEnabled: true,
  signInAliases: { email: true },
  signInCaseSensitive: false,
  autoVerify: { email: true },
  standardAttributes: { email: { required: true, mutable: true } },
  accountRecovery: cognito.AccountRecovery.EMAIL_ONLY,
  signInPolicy: {
    allowedFirstAuthFactors: { password: true, passkey: true, emailOtp: true },   // ③ password は Cognito の仕様で外せない（PasswordAuthenticationCannotDisabled）
  },
  passkeyRelyingPartyId: props.appDomain,                          // ④ 配信ドメインと完全一致させる
  passkeyUserVerification: cognito.PasskeyUserVerification.REQUIRED,   // パスキー必須にするので本人確認（顔・指紋・PIN）も必須
  deletionProtection: true,
});

this.userPoolClient = this.userPool.addClient('WebClient', {
  generateSecret: false,
  preventUserExistenceErrors: true,
  authFlows: { user: true },    // ⑤ USER_AUTH だけ。パスワードの経路（userPassword・userSrp）を開けないことで入口を閉じる
  accessTokenValidity: cdk.Duration.minutes(60),
  idTokenValidity: cdk.Duration.minutes(60),
  refreshTokenValidity: cdk.Duration.days(30),
});
```

- ④ の RP ID には、利用者がアクセスするドメインを指定する。`dxxxx.cloudfront.net` のような配信基盤の既定ドメインでも動くが、後からカスタムドメインへ移すと RP ID が変わり、**登録済みのパスキーは全部使えなくなる**。カスタムドメインを付ける予定があるなら、パスキーを入れる前に済ませておく。
- 自動の検査でログインが要る場合は `adminUserPassword: true` だけ足し、`admin-initiate-auth` で入る。AWS の認証情報が要るため、利用者向けの入口にはならない。
- メールを日本語にするには、カスタムメッセージの Lambda トリガーで、確認コード用の `CustomMessage_SignUp` とログインコード用の `CustomMessage_Authentication` の件名と本文を差し替える。パスワードなしのログインも `CustomMessage_Authentication` を通る。
- `featurePlan: ESSENTIALS` は MAU 課金が発生する。デモ規模なら無視できるが、LITE からの変更なので認識しておく。

### フロント側（aws-amplify v6）

```ts
// パスキーでログイン
await signIn({ username: email, options: { authFlowType: 'USER_AUTH', preferredChallenge: 'WEB_AUTHN' } });

// メールのコードでログイン（nextStep は CONFIRM_SIGN_IN_WITH_EMAIL_CODE）
await signIn({ username: email, options: { authFlowType: 'USER_AUTH', preferredChallenge: 'EMAIL_OTP' } });
await confirmSignIn({ challengeResponse: code });

// パスワードなしで新規登録 → 確認コードでそのままログイン（このあとパスキーの登録画面へ）
await signUp({ username: email, options: { userAttributes: { email }, autoSignIn: { authFlowType: 'USER_AUTH' } } });
await confirmSignUp({ username: email, confirmationCode: code });   // nextStep は COMPLETE_AUTO_SIGN_IN
await autoSignIn();

// メールのコードで入った直後にパスキーを登録し、いったんサインアウトしてパスキーで入り直す
await associateWebAuthnCredential();
await signOut();
```

`Amplify.configure` の `Auth.Cognito` には `userPoolId` と `userPoolClientId` を渡すだけでよい。Google を使うときだけ `loginWith.oauth` を足す（次節）。

## 4. Google ログイン

### OAuth クライアントはデモごとに作らず、共通の1つを使い回す

同意画面のアプリ名は GCP プロジェクト単位で1つなので、デモごとにクライアントを作っても名前は分けられない。
デモ用の中立な名前でプロジェクトとクライアントを1つ用意し、以後のデモは全部これを使い回す。

| 項目 | 決め方 |
|---|---|
| GCP プロジェクト | デモ専用に1つ作る |
| 同意画面のアプリ名 | 利用者に表示されるため、特定のデモ名にせず中立な名前にする |
| 公開ステータス | 本番環境（テストユーザーの登録なしで誰でもログインできる） |
| Client ID | CDK のコンテキストで渡す（秘密ではない） |
| Client Secret | デプロイ先の AWS アカウントへ置く（下の「client secret の置き場」） |

新しいデモを足すときの作業は次の2つだけになる。

1. Google Cloud Console でそのクライアントを開き、承認済みリダイレクト URI に新しい Cognito ドメインの `/oauth2/idpresponse` を1行足す
2. そのデモの AWS アカウントへ Secret を入れ、CDK に `googleClientId` を渡す

> 組織の Google Workspace 配下の GCP プロジェクトは、同意画面が「内部」（`orgInternalOnly`）になっていることがある。
> その場合は組織のアカウントしかログインできず、外部の人が触るデモでは機能しないため、プロジェクトを選ぶ前に同意画面のユーザータイプを確かめる。
>
> 2026-08 時点では、`gcloud` でも API でもクライアントの作成と編集はできず、リダイレクト URI の追記も含めて Console のブラウザ操作が唯一の手段になる。根拠は3つある。
> - `gcloud alpha iap oauth-clients` は IAP 専用で、ヘルプ自身が「プロジェクト内の全 OAuth クライアントの管理 API としては使えない」と明記している。加えて IAP OAuth Admin API は 2026-03-19 に完全停止している
> - `iap v1` の discovery を見ると `projects.brands.identityAwareProxyClients` の method は `create/get/list/delete/resetSecret` だけで更新系がない。停止していなくても URI は足せない
> - Google の公開 API 一覧（`https://www.googleapis.com/discovery/v1/apis`）に、OAuth クライアントを管理する API 自体が存在しない
>
> 人に操作を頼むときは、クライアントの編集画面まで開ける URL を渡す。URL は次の形になる。
> `https://console.cloud.google.com/auth/clients/<クライアントID>?project=<プロジェクトID>`

### 実装に必要なもの

Hosted UI 用の Cognito ドメイン、Google の OAuth クライアント ID / Secret、IdP 登録、App Client の OAuth 設定を用意する。

```ts
supportedIdentityProviders: [cognito.UserPoolClientIdentityProvider.COGNITO, cognito.UserPoolClientIdentityProvider.GOOGLE],
oAuth: {
  flows: { authorizationCodeGrant: true },
  scopes: [cognito.OAuthScope.OPENID, cognito.OAuthScope.EMAIL, cognito.OAuthScope.PROFILE],
  callbackUrls: [`https://${appDomain}/`, 'http://localhost:5173/'],
  logoutUrls:   [`https://${appDomain}/`, 'http://localhost:5173/'],
},
```

フロント側は `signInWithRedirect({ provider: 'Google' })` を呼べばよい。

Amplify Gen2 の `defineAuth` では「スコープ」が2か所にあり、書き方が逆になる。ここを取り違えると、デプロイも構成検査も通ったうえで Google のログイン画面が `invalid_scope` で開かない。

| 場所 | 何のスコープか | 書き方 |
|---|---|---|
| `externalProviders.scopes` | Cognito のアプリクライアントが出すトークンの範囲 | 大文字の列挙（`['EMAIL','PROFILE','OPENID']`） |
| `externalProviders.google.scopes` | Google へそのまま渡る生の文字列 | 小文字（`['openid','email','profile']`） |

後者に大文字を書くと `authorize_scopes` が `"EMAIL PROFILE OPENID"` として IdP に入り、Google が `invalid=[OPENID]` を返す。EMAIL と PROFILE は通ってしまうため、症状が OPENID にしか出ず気づきにくい。

この種の失敗は AWS 側をいくら見ても分からない。デプロイ後に Cognito の認可エンドポイントへリクエストを送り、`accounts.google.com` のログイン画面へ遷移するかを確かめる（サインインは不要）。エラー時は `authError` クエリに base64 で理由が入っている。

```bash
curl -s -o /dev/null -L -w '%{url_effective}\n' \
  "https://<Cognitoドメイン>.auth.<region>.amazoncognito.com/oauth2/authorize?identity_provider=Google&client_id=<アプリクライアントID>&response_type=code&scope=openid+email+profile&redirect_uri=https%3A%2F%2F<配信ドメイン>%2F"
```

`.../signin/oauth/error?authError=...` へ遷移したら失敗している。`authError` を base64url デコードすると、`invalid_scope` や `redirect_uri_mismatch` などの理由が平文で読める。

### client secret の置き場

`cognito.UserPoolIdentityProviderGoogle` の L2 は secret を CloudFormation テンプレートへ平文で残す。marp-agent では、秘密値を state に残さないカスタムリソース（`google-idp-manager`）で IdP を作っている。

> 組織の管理下にある AWS アカウントでは、SCP で `secretsmanager:CreateSecret` が拒否されていることがある。marp-agent の handler は Secrets Manager から読む実装なので、その場合は SSM Parameter Store の SecureString に置き換える。Lambda 実行ロールには `ssm:GetParameter` と、SecureString を復号するための `kms:Decrypt` を付ける。

### 段階的に入れてよい

Google ログインには OAuth クライアント作成や承認済みリダイレクト URI の追加といった GCP 側の作業が要る。クライアント ID が渡されたときだけ Google を有効にする実装にしておくと、パスキーだけ先にリリースできる。marp-agent では `this.node.tryGetContext('googleClientId')` の有無で分岐している。

### 同じメールアドレスの重複プロフィール

Cognito は、メールアドレスが同じでもローカルユーザーと Google ユーザーを自動では統合しない。放置すると同じ人に2つのプロフィールができる。marp-agent では preSignUp トリガー（`google-link`）を使い、確認済みメールアドレスが一致する既存プロフィールへ `AdminLinkProviderForUser` でリンクしている。デモアプリで既存利用者がいないなら、初期は省いてよい。

## 5. デモアプリでの判断（外部の人が触る場合）

- Google の同意画面に出るアプリ名は GCP プロジェクトのブランディングで決まる。クライアント ID を別に作っても同じプロジェクトなら名前は変わらないため、外部の人に見せるデモで無関係な別アプリの名前が出る状態にしない。
- 管理を楽にするなら、デモごとに作るのではなく、デモ共通の中立な名前でプロジェクトとクライアントを1つ用意し、以後のデモはリダイレクト URI を1行足して使い回す。
- セキュリティ要件の厳しい組織の利用者は、業務用 Google アカウントを外部アプリへ繋ぐことに抵抗がある。Google を選択肢に出す場合でも、片方だけにはせずメール経路を同格で並べる。

## 6. 検証（実装完了と言う前に）

パスキーは「画面が出た」だけでは動作確認にならない。次を実操作で確認する。

1. メールで新規登録 → 確認コード → その場でパスキーの登録画面が出ること。登録せずに API を呼ぶと 403 になること
2. パスキー登録 → いったんサインアウト → パスキーでログインし、API が中身を返すこと
3. パスキー未登録の状態でパスキーを押し、共通エラーが出てメールのコードへ戻れることと、届いたコードのメールが日本語になっていること
4. Google ログイン（有効にした場合）
5. PC と iPhone の両方（iOS Simulator か実機の Safari）

`localhost` は RP ID が `localhost` になるため、本番ドメインで登録したパスキーはローカルでは使えない。メールのコードだけでは API が 403 を返すので、ローカルでは確認用アカウントで確認する。画面だけを手元で起動し、本番の User Pool につないで試してもよい。

### 改修後の本番画面はエージェントが自分でログインして確かめる

メールのコードやパスキーは利用者の手元に届くため、エージェントは「ログインできないので本番は目視していない」で作業を終えがちになる。モックで通っても、実データで欄の幅が変わって本番だけ崩れることがあるので、見た目の改修ほど本番で撮る。

- User Pool に、管理者ではない確認用アカウントを1つ作る（利用者のアドレスの `+check` のような別名など）
- 確かめる数秒だけ、AWS の権限で `AdminSetUserPassword` の一時パスワードを付け、`USER_AUTH` の `PASSWORD` でトークンを受け取る。受け取ったらすぐ乱数のパスワードへ戻し、終わったら `AdminUserGlobalSignOut` する
- トークンは画面にもファイルにも出さず、ヘッドレスのブラウザの localStorage（Amplify v6 の `CognitoIdentityServiceProvider.<clientId>.…` のキー）へ直接入れる。保存しておく秘密が無く、鍵の代わりは手元の AWS のログインになる
- 名簿どおりにユーザーをそろえる仕組みがあるなら、確認用アカウントを名簿にも1行足す。足さないと同期で消える
- 利用者本人のアカウントにパスワードを付けると、本人のログインの方式が変わるので使わない
