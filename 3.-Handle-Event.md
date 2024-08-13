# Handle Event
```py
from logging import getLogger
import discord
from dncore import DNCoreAPI
from dncore.plugin import Plugin
from dncore.event import onevent
from dncore.events import ReadyEvent, MessageEvent

log = getLogger(__name__)


class ExampleTestPlugin(Plugin):
    def __init__(self):
        self.use_intents = (discord.Intents.dm_messages, )  # messageイベントに必要なIntentを設定

    @onevent(monitor=True)
    async def on_ready(self, event: ReadyEvent):
        client = DNCoreAPI.client()  # type: discord.Client
        user = client.user  # type: discord.ClientUser
        log.info(f"ユーザー {user} として接続しました！")

    @onevent(monitor=True)
    async def on_message(self, event: MessageEvent):
        if not isinstance(event.channel, discord.DMChannel):
            return
        await event.channel.send(f"こんにちは！ {event.author.name}さん！")
```
---
## 各行の説明
イベント処理に必要なメソッドとクラスをインポートします
```py
from dncore.event import onevent
from dncore.events import ReadyEvent, MessageEvent
```
---
asyncメソッドで`@onevent`デコレーションを使うことで、そのメソッドをイベントのハンドラとして宣言します
```py
@onevent(monitor=True)
```
> [!NOTE]
> `monitor` が `True` に設定されているので、このハンドラの処理による遅延は他のハンドラに影響しません。

> [!NOTE]
> [oneventメソッド](../blob/develop/dncore/event/event.py#L59)には、ハンドラに関する設定ができます。
> - ハンドル優先度 `priority=`
> - 読み込み専用ハンドラ `monitor=`
> - キャンセルされたイベントを無視 `ignore_cancelled=`
---
イベントの処理部分です。
```py
async def on_ready(self, event: ReadyEvent):
    client = DNCoreAPI.client()  # type: discord.Client
    user = client.user  # type: discord.ClientUser
    log.info(f"ユーザー {user} として接続しました！")
```
## その他
- イベントのハンドル登録は[EventListenerクラス](../blob/develop/dncore/event/event.py#L74)を継承する必要があります
- [Cancellableクラス](../blob/develop/dncore/event/event.py#L17)を継承するイベントはキャンセルすることができます
- [Eventクラス](../blob/develop/dncore/event/event.py#L13)を継承したクラスを作成するとイベントを自作できます