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
    @onevent(monitor=True)
    async def on_ready(self, event: ReadyEvent):
        client = DNCoreAPI.client()

        log.info(f"

        await ctx.send_info(f"こんにちは！ `{ctx.prefix}{ctx.execute_name}` が実行されたよ！")