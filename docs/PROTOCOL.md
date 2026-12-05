# Antigravity 插件 @ 菜单（context provider）协议笔记

Antigravity 没有公开这部分文档。下面是在 **Antigravity 2.38.0 桌面版（macOS）** 上观察和验证到的行为，升级后可能变化。

## 声明

写在插件的 `plugin.json` 里：

```json
"extensions": {
  "com.google.antigravity": {
    "contextProviders": {
      "<id>": {
        "trigger": "lark-find",          // 需匹配 ^[a-z][a-z0-9+.-]*，用户打 @<trigger>:关键词
        "label": "飞书寻找",               // @ 菜单里的分类名
        "iconUri": "https://…",           // 见下文「图标」
        "command": ["${PLUGIN_ROOT}/bin/…", "…"],
        "persistent": true,               // 常驻进程；false 则每次请求起一个进程
        "debounceMs": 450,                // 用户停止输入多久后才搜
        "options": ["multi-word"],        // 可选：允许关键词里有空格
        "uriPatterns": ["^https://…"]     // 可选：粘贴匹配的链接时调用 ResolveUri
      }
    }
  }
}
```

插件放在 `~/.gemini/config/plugins/<目录>/` 下，Antigravity 会自动热加载。界面要等服务端开关 `enable-plugin-context-providers` 打开，才会显示第三方入口。

## 传输

- 通过 stdin/stdout 通信，**一行一个 JSON-RPC 2.0 帧**，以 `\n` 结尾。stdout 上不能输出别的内容。
- 请求：`{"jsonrpc":"2.0","id":7,"method":"exa.plugin_context_pb.ContextProviderService/Search","params":{"query":"zs"}}`
- 回复：`{"jsonrpc":"2.0","id":7,"result":{…}}`，或者 `{"jsonrpc":"2.0","id":7,"error":{"code":13,"message":"…"}}`
- 常驻模式下，进程环境变量里有 `JETSKI_STDIORPC_PERSISTENT=1`。`id` 是十进制整数，可以有多个请求同时在等回复。
- 非常驻模式下，请求写进 stdin，Antigravity 只读 stdout 的第一行。
- 拉起插件时会带上这几个环境变量：`PLUGIN_ROOT`、`PLUGIN_DATA`、`ANTIGRAVITY_APP_DATA_DIR`。

## 方法（protojson：字段用 lowerCamelCase，枚举写名字）

| 方法 | 参数 | 结果 |
|---|---|---|
| `Probe` | `minVersion`, `maxVersion` | `contractVersion`（当前是 1）, `status`（`PROBE_STATUS_OK` / `_UNAUTHENTICATED` / `_ERROR` …）, `statusMessage`, `userHelp` |
| `Search` | `query`, `pageToken` | `ok`, `items[]`（`uri`, `label`, `description`, `iconUri`；`uri` 和 `label` 必填）, `cacheTtlSeconds`, `nextPageToken`, `failureKind`, `errorMessage`, `userHelp` |
| `ResolveUri` | `uri` | `ok`, `item`, `failureKind`, `errorMessage`, `userHelp` |

- `failureKind` 的取值：`CONTEXT_FAILURE_KIND_UNAUTHENTICATED`、`_RATE_LIMITED`、`_UNAVAILABLE`。`ok:false` 的结果会在菜单里显示成一行不可选的提示，文字取 `userHelp`。
- 用户选中一项后，agent 收到的是 `@[label](uri)`，外加一段 `Provider: <trigger>, Label: …, Value: <uri>, Uri: <uri>`。**`description` 只在菜单里显示，不会给 agent。**
- `description` 为空时，菜单会把 `uri` 去掉最后一段后剩下的路径当灰字显示（比如 `lark://user/ou_x` 会显示成「/」）。不想要灰字，就给一个空格。

## 时限、取消和重启

- 每次 Search 的时限是 **10 秒**（从界面发出请求算起），超时会报 `context deadline exceeded`；Probe 的时限是 5 秒。
- 进程闲置 **5 分钟**后被回收。
- **冷启动**：新起的进程在回出第一个结果之前，Antigravity 只往里发一个请求，其余的在外面排队。这段时间里的取消不计数。
- **取消**：用户继续打字时，旧的请求会被取消，Antigravity 发 `{"id":N,"cancel":true}`。Antigravity 会记下「已取消但插件还没回任何结果」的次数，**插件对还在等待中的请求回出任何一个结果，这个数就清零**；对已取消的请求回复不算数。**这个数到 2 时，Antigravity 直接杀掉插件进程。**
- 所以，搜索依赖网络的插件，应该在远小于 10 秒的时间内回话（本插件是 4 秒），慢的部分放到后台。

## 图标

- 分类的 `iconUri` 会先经过 Antigravity 后台的处理：只有 `https` 并且域名属于 `google.com`、`gstatic.com`、`googleusercontent.com`、`googleplex.com` 的才原样保留。其他网址和 `data:` URI 一律丢弃；相对路径会改成 `file://`，而 @ 菜单显示不了 `file://`。
- 搜索结果每一项的 `iconUri` 不受这个限制：可以用任意 `http(s)`、`data:image/…`，也可以用 Antigravity 内置的 Material 图标名，比如 `person`、`group`、`chat`、`forum`。
