# Create Plugin
ExampleTest プラグインを作成します

## Step 1
- `dncore/extensions` ディレクトリに、プラグインのPythonモジュールフォルダ `exampletest` を作成します。<br>
> [!NOTE]
> `dncore/extensions` フォルダがない場合は作成してください

## Step 2
- `exampletest` フォルダ下に、３つのファイルを作成します
<pre>
dncore/extensions/
└── exampletest/
    ├── __init__.py
    ├── main.py
    └── plugin.yml
</pre>
---

#### \_\_init__.py
> ```py
> ```

#### main.py
> ```py
> from logging import getLogger
> from dncore.plugin import Plugin
>
> log = getLogger(__name__)
> 
> 
> class ExampleTestPlugin(Plugin):
>     def __init__(self):
>         # プラグインに必要な変数を初期化する
>         pass
> 
>     async def on_enable(self):
>         # 有効化する時に実行する処理
>         log.info("Hello Example!")
> 
>     async def on_disable(self):
>         # 無効化する時に実行する処理
>         pass
> ```

#### plugin.yml
> ```yml
> # プラグイン名
> name: ExampleTestPlugin
> # プラグインバージョン (eg. `x.y.z` or `x.y.z/yyyymmdd`)
> version: 1.0.0
> # メインクラス
> main: exampletest.main.ExampleTestPlugin
> # プラグインの簡単な説明
> description: "サンプル用のプラグイン"
> # 必要なdnCoreバージョン
> dncore: 6.0.0
> # 作成者
> authors: [ Necnion8 ]
> # 依存プラグイン
> depends: [ ]
> # 必要なライブラリ (pip名)
> libraries: [ ]
> # プラグインの更新履歴
> changelog:
>   "1.0.0": |-
>     初めてのプラグイン
> ```

## Step 3
- 完成！ dnCore を起動してみましょう。`Hello Example!` というログが表示されていれば成功です。
