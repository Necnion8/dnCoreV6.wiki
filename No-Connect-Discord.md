# No Connect Discord
起動時にDiscordに接続しないようにするには、設定の以下を変更してください。

> config/config.yml

```yml
discord:
  token: ""  # すでに設定されている場合はそのままでOKです
debug:
  no_connect: true
```