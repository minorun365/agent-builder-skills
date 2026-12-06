# ツールの定義

## ツールの定義

### 関数デコレータ方式
```python
from strands import Agent, tool

@tool
def get_weather(city: str) -> str:
    """指定した都市の天気を取得します。

    Args:
        city: 都市名

    Returns:
        天気情報
    """
    return f"{city}の天気は晴れです"

agent = Agent(
    model="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    tools=[get_weather],
)
```

### クラス方式
```python
from strands import Agent, Tool

class WeatherTool(Tool):
    name = "get_weather"
    description = "指定した都市の天気を取得します"

    def run(self, city: str) -> str:
        return f"{city}の天気は晴れです"

agent = Agent(
    model="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    tools=[WeatherTool()],
)
```

### ツール駆動型の出力パターン

LLMの出力をフロントエンドでフィルタリングするのが難しい場合は、出力専用のツールを作って、そこから出力させる方式が有効だ。

```python
# グローバル変数で出力を保持
_generated_markdown: str | None = None

@tool
def output_slide(markdown: str) -> str:
    """生成したスライドのマークダウンを出力します。

    Args:
        markdown: Marp形式のマークダウン全文

    Returns:
        出力完了メッセージ
    """
    global _generated_markdown
    _generated_markdown = markdown
    return "スライドを出力しました。"

agent = Agent(
    model="us.anthropic.claude-sonnet-4-5-20250929-v1:0",
    system_prompt="スライドを作成したら、必ず output_slide ツールを使って出力してください。",
    tools=[output_slide],
)
```

この方式のメリットは次のとおり。
- フロントエンドでテキストを除去する処理が不要になる
- ツール使用中のステータスを表示しやすい
- マークダウンがテキストストリームに混入しない

### 外部APIカスタムツール（追加パッケージ不要）

外部REST APIを呼ぶカスタムツールは、標準ライブラリの `urllib.request` で実装すると、requirements.txtにパッケージを追加せずに済む。

```python
import json
import os
import urllib.request

from strands import tool

TAVILY_API_KEY = os.environ.get("TAVILY_API_KEY", "")

@tool
def web_search(query: str) -> str:
    """ウェブ検索を行い、最新の情報を取得します。

    Args:
        query: 検索クエリ

    Returns:
        検索結果のテキスト
    """
    req = urllib.request.Request(
        "https://api.tavily.com/search",
        data=json.dumps({
            "query": query,
            "max_results": 5,
            "search_depth": "basic",
            "include_answer": True,
        }).encode("utf-8"),
        headers={
            "Authorization": f"Bearer {TAVILY_API_KEY}",
            "Content-Type": "application/json",
        },
        method="POST",
    )

    with urllib.request.urlopen(req, timeout=30) as resp:
        result = json.loads(resp.read().decode("utf-8"))

    parts = []
    if result.get("answer"):
        parts.append(f"【要約】\n{result['answer']}")
    for item in result.get("results", []):
        title = item.get("title", "")
        url = item.get("url", "")
        content = item.get("content", "")
        parts.append(f"■ {title}\n{url}\n{content}")

    return "\n\n".join(parts) if parts else "検索結果が見つかりませんでした。"
```

`tavily-python` パッケージを使う方法もあるが、`urllib.request` なら依存パッケージを増やさずに済む。Docker/AgentCoreのビルド時間の短縮にもつながる。

---


## 同じ回のツール呼び出しは並行に動く

モデルが1回の返事で複数のツール呼び出しを返すと、Strands は既定で `ConcurrentToolExecutor` を使い、それらを並行に実行する（`Agent(tool_executor=None)` のとき）。「3つのファイルをそれぞれ変換して」のような頼みでは、同じツールが同時に3回走る。

- 在庫や残高のように同じ行を書き換えるツールは、同時の呼び出しどうしがぶつかる。DynamoDB の `TransactWriteItems` は同じ項目への同時のトランザクションを、理由 `TransactionConflict` で取り消す（`ConditionalCheckFailed` とは別の理由）。理由を見て、少し待ってやり直す。条件の不成立と取り違えてエラーの文をモデルへ返さない
- 「この回ではもう処理した」のような状態を見て2回目を断る検査は、同時の呼び出しが両方とも通り抜ける。1回に限りたいなら、条件付きの書き込みで止める
- 呼び出しの順番を前提にしない。返事に残り件数のような値を載せると、先に終わった1本目でも、全部を数えたあとの値になることがある
- ツールの中の例外は、モデルには失敗したことしか伝わらず、ログにも残らないことがある。想定される失敗は status 付きの返事に変え、ログへ記録する
- 順に動かしたいときは `from strands.tools.executors import SequentialToolExecutor` で `Agent(tool_executor=SequentialToolExecutor())` を渡す
