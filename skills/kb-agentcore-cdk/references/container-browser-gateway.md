# Containers, browser tool, and gateway

## 目次

- Dockerfileの例
- コンテナライフサイクルと環境変数
  - コンテナはセッション単位でキャッシュされる
  - CDK デプロイしてもコンテナはすぐに入れ替わらない
  - 定期実行×固定セッションIDは「デプロイが永遠に反映されない」罠
- ツール単位のアクセス制御パターン
  - 実装パターン
- AgentCoreBrowser（ビルトインブラウザツール）
  - ツール登録の注意: `.browser` メソッドを渡す
  - AgentCoreBrowser もローカルの Playwright ドライバー（node）を起動する
  - CodeZip デプロイで Playwright ドライバーの実行権限が落ちる（AgentCoreBrowser・LocalChromiumBrowser の両方）
  - Browser Tool の IAM 権限
- AgentCore Gateway Policy
  - ENFORCE モードが AWS_IAM で Internal Failure
- WebSocket 認証
  - AgentCore WebSocket: JWT 認証が使えない
- Dockerfile: PyAudio ビルド失敗（strands-agents[bidi]）

## Dockerfileの例

```dockerfile
FROM python:3.12-slim

WORKDIR /app

# システム依存（Marp CLI用のChromium等）
RUN apt-get update && apt-get install -y --no-install-recommends \
    chromium \
    fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/* \
    && fc-cache -fv

# Python依存
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

COPY . .

# AgentCore SDKはポート8080を使用
EXPOSE 8080

# Chromium設定
ENV PUPPETEER_EXECUTABLE_PATH=/usr/bin/chromium
ENV PUPPETEER_SKIP_CHROMIUM_DOWNLOAD=true

# OTELの自動計装を有効にして起動
CMD ["opentelemetry-instrument", "python", "agent.py"]
```

---

## コンテナライフサイクルと環境変数

### コンテナはセッション単位でキャッシュされる

AgentCore Runtime は `runtimeSessionId` ごとにコンテナをルーティングする。同じセッションIDで呼び出すと同じコンテナが再利用される。

- デフォルトのアイドルタイムアウト: 900秒（15分）
- デフォルトの最大ライフタイム: 28800秒（8時間）

### CDK デプロイしてもコンテナはすぐに入れ替わらない

`npx cdk deploy` でコードや環境変数を更新しても、既存の実行中コンテナは古いコードと環境変数のまま動き続ける。新しい設定は新しく起動するコンテナにだけ反映される。

対処法: `stop-runtime-session` で既存セッションを停止する。

```bash
aws bedrock-agentcore stop-runtime-session \
  --runtime-session-id "セッションID" \
  --agent-runtime-arn "arn:aws:bedrock-agentcore:REGION:ACCOUNT:runtime/RUNTIME_NAME" \
  --qualifier DEFAULT \
  --region REGION
```

次回の呼び出し時に新しいコンテナが起動し、最新のコードと環境変数が反映される。セッションを停止すると、エージェント内のメモリにある会話履歴もリセットされる。

### 定期実行×固定セッションIDは「デプロイが永遠に反映されない」罠

EventBridge Scheduler などの定期実行で毎回同じ `runtimeSessionId` を使うと、実行間隔がアイドルタイムアウトの15分より短い場合、セッションが延命され続けて旧バージョンのコンテナが永遠に生き残る。`cdk deploy` は成功し、エンドポイントの `liveVersion` も新しくなるのに、定期実行だけ旧コードで動き続ける。

推奨順の対処法は次のとおり。

1. 定期実行やバッチ処理では毎回ランダムなセッションIDにする。会話状態が不要なら固定にする意味がない。

```typescript
function buildAgentRuntimeSessionId(request: AgentRequest): string {
  // 定期実行系はセッション固定するとデプロイが反映されないため毎回新セッション
  if (request.mode !== "slack_app_mention") {
    return `my-bot-${randomUUID()}`;
  }
  // 対話系のみスレッド単位で安定化
  const hash = createHash("sha256").update(stableKey).digest("hex");
  return `my-bot-${hash}`;
}
```

2. デプロイ直後に `stop-runtime-session` で該当セッションを止める。ただしセッションIDの逆算が必要になるため、運用が面倒になる。

確認方法: 生成物のメタデータとしてモデル名やプロンプトバージョン等を DynamoDB 等に記録しておくと、「デプロイしたのに旧挙動」に気づける。エンドポイントは `aws bedrock-agentcore-control get-agent-runtime-endpoint --endpoint-name DEFAULT` で `liveVersion` を確認できるが、liveVersion が新しくても既存セッションは旧コンテナのままなので騙されないこと。

---

## ツール単位のアクセス制御パターン

特定のツールだけを許可されたユーザーに制限し、他のツールは誰でも使えるようにする方式である。

### 実装パターン

1. 呼び出し元からペイロードに `user_id` を含める
2. エージェント側でコンテナ起動時に1回、モジュールレベルで `ALLOWED_USER_IDS` 環境変数を読み込む
3. 制限対象のツール内でユーザーIDを照合し、不一致なら拒否メッセージを返す

```python
ALLOWED_USER_IDS = set(
    uid.strip()
    for uid in os.environ.get("ALLOWED_USER_IDS", "").split(",")
    if uid.strip()
)
_current_user_id: str | None = None

@tool
def restricted_tool() -> str:
    """許可されたユーザーのみ使用可能なツール"""
    if ALLOWED_USER_IDS and _current_user_id not in ALLOWED_USER_IDS:
        return "この機能は許可されたユーザーのみ利用できます。"
    # ... 本来の処理

@app.entrypoint
async def invoke_agent(payload, context):
    global _current_user_id
    _current_user_id = payload.get("user_id")
    # ...
```

ポイント:
- `ALLOWED_USER_IDS` が空で未設定の場合は、`if ALLOWED_USER_IDS and ...` の判定により全員を許可する
- `ALLOWED_USER_IDS` はモジュールレベルで読み込まれるため、変更時はセッションを停止する必要がある

---

## AgentCoreBrowser（ビルトインブラウザツール）

### ツール登録の注意: `.browser` メソッドを渡す

`AgentCoreBrowser()` インスタンスをそのまま `tools` に渡すと「unrecognized tool specification」エラーになる。`@tool` デコレータ付きの `.browser` メソッドを渡す必要がある。

```python
from strands_tools.browser import AgentCoreBrowser

browser = AgentCoreBrowser()

# NG: インスタンスそのまま -> unrecognized tool specification
agent = Agent(tools=[browser, ...])

# OK: .browser メソッドを渡す
agent = Agent(tools=[browser.browser, ...])
```

`LocalChromiumBrowser` も同様に `local.browser` を渡す。

### AgentCoreBrowser もローカルの Playwright ドライバー（node）を起動する

ブラウザ本体は AgentCore Browser Service（リモート）で動くが、`strands_tools.browser.AgentCoreBrowser` は接続のために手元で `async_playwright().start()` を呼び、Playwright の node ドライバーを起動してから `connect_over_cdp` でリモートへつなぐ。ローカルの Chromium は要らないが、node ドライバーは `LocalChromiumBrowser` と同じく要る。「リモートブラウザだからドライバーは不要」という説明を見かけても、それを前提にデプロイ方式を選ばない。

- `create_browser_session()` は、Playwright が起動していなければ起動してから `chromium.connect_over_cdp(...)` を呼ぶ
- 手元で `playwright/driver/node` の実行権限を外すと、`async_playwright().start()` が `Cannot launch Node.js executable ... Permission denied` で落ちる。CodeZip で起きる `PermissionError: /var/task/playwright/driver/node` と同じ箇所
- 権限を外したままでも、実行権限付きのコピーを `PLAYWRIGHT_NODEJS_PATH` で指せば起動できる

### CodeZip デプロイで Playwright ドライバーの実行権限が落ちる（AgentCoreBrowser・LocalChromiumBrowser の両方）

CodeZip のパッケージングで node ドライバーの実行ビット（`+x`）が失われ、ブラウザツールの初回呼び出しで上の `PermissionError` になる。

- 第一候補は Container デプロイにする。Dockerfile で権限を持たせられるので起きない
- CodeZip のままなら、`/tmp` へ node をコピーして `chmod +x` し、`PLAYWRIGHT_NODEJS_PATH` で指す。`/var/task/` は読み取り専用なので `os.chmod()` では変えられない
- このコピーは `get_agent()` などの遅延初期化の中で行う。node は百数十MBあり、モジュールの読み込み時にコピーするとデプロイ時のヘルスチェックがタイムアウトして失敗する

### Browser Tool の IAM 権限

`agentcore deploy` のデフォルトロールには Browser Tool の権限がない。以下を手動で追加する必要がある。

```json
{
  "Effect": "Allow",
  "Action": "bedrock-agentcore:*",
  "Resource": "*"
}
```

注意: `GetBrowserSession` と `StartBrowserSession` だけでは不十分である。WebSocket automation stream 接続に追加の隠しアクションが必要なため、テスト時は `bedrock-agentcore:*` のフルアクセスにしておくと確実になる。本番では最小権限に絞り込むこと。

---

## AgentCore Gateway Policy

### ENFORCE モードが AWS_IAM で Internal Failure

症状: `authorizerType: AWS_IAM` のゲートウェイに Policy Engine を ENFORCE モードで関連付けると、`tools/list` や `tools/call` が以下のエラーで失敗する。
```
Tool Execution Denied: Policy Evaluation Internal Failure
```
LOG_ONLY モードでは正常にツール呼び出しが通過する。

原因: Policy Engine の ENFORCE は `CUSTOM_JWT`（OAuth/Cognito）認証専用である。Cedar スキーマの Principal Type が `AgentCore::OAuthUser` に固定されており、JWT の `sub` クレームから principal を構築する設計になっている。`AWS_IAM` 認証では principal エンティティを構築できず、Internal Failure になる。

解決策: Policy Engine、特に ENFORCE モードを使うには `CUSTOM_JWT` 認証のゲートウェイが必要になる。

```python
# NG: AWS_IAM + ENFORCE → Internal Failure
agentcore.create_gateway(
    name="my-gateway",
    authorizerType="AWS_IAM",
    policyEngineConfiguration={"enforcementMode": "ENFORCE", ...},
)

# OK: CUSTOM_JWT + ENFORCE → 動作する
agentcore.create_gateway(
    name="my-gateway",
    authorizerType="CUSTOM_JWT",
    authorizerConfiguration={"usingJWT": {"discoveryUrl": "https://cognito-idp.../.well-known/openid-configuration", ...}},
    policyEngineConfiguration={"enforcementMode": "ENFORCE", ...},
)
```

補足:
- `authorizerType` は既存ゲートウェイでは変更できず、`update_gateway` を呼ぶと `ValidationException` になるため、新規作成が必要である
- Cedar ポリシーで `principal.hasTag("department")` 等を使う場合、JWT トークンにカスタムクレームが必要になる

---

## WebSocket 認証

### AgentCore WebSocket: JWT 認証が使えない

症状: ブラウザから AgentCore の WebSocket エンドポイントに接続しようとすると認証エラーになり、接続できない。

原因: `RuntimeAuthorizerConfiguration.usingJWT()` で設定した JWT 認証は HTTP invocations 用である。ブラウザの WebSocket API はカスタムヘッダーを設定できないため、JWT トークンを渡せない。

解決策: JWT 認証を削除し、IAM (SigV4) 事前署名 URL と Cognito Identity Pool の構成に変更する。

```typescript
// CDK: Identity Pool の認証済みロールに権限付与
authenticatedRole.addToPrincipalPolicy(new iam.PolicyStatement({
  actions: ['bedrock-agentcore:InvokeAgentRuntimeWithWebSocketStream'],
  resources: [runtime.agentRuntimeArn, `${runtime.agentRuntimeArn}/*`],
}));
```

```typescript
// ブラウザ: SigV4 presigned URL で WebSocket 接続
const signer = new SignatureV4({
  service: 'bedrock-agentcore', region, credentials, sha256: Sha256,
});
const presigned = await signer.presign(request, { expiresIn: 300 });
const ws = new WebSocket(`wss://...?${queryString}`);
```

---

## Dockerfile: PyAudio ビルド失敗（strands-agents[bidi]）

症状: Docker ビルド時に `strands-agents[bidi]` をインストールする際、PyAudio のビルドが失敗する。

原因: Python slim イメージには C コンパイラと PortAudio ライブラリが含まれていない。

解決策: `portaudio19-dev` と `build-essential` を追加する。

```dockerfile
RUN apt-get update && apt-get install -y --no-install-recommends \
    portaudio19-dev build-essential \
    && rm -rf /var/lib/apt/lists/*
```

---
