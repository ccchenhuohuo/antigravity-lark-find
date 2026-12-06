# 飞书寻找 Lark Find

在 [Antigravity](https://antigravity.google) 的对话框里 @ 飞书同事和群，把人直接交给 agent。

![飞书寻找：撕掉在飞书和 Antigravity 之间来回复制粘贴的旧做法，打 @ 就能找到飞书同事和群](docs/demo.gif)

[看完整介绍片（70 秒）](docs/demo.mp4)。片中演了两种常见用法：子会话卡住时，开 side question @ 同事，让 AI 去你们的聊天里找答案，再转回主会话；同事在飞书上来问时，让 AI 读完聊天和项目代码，起草回复，你确认后再发。画面里的人名和数据都是虚构的。

## 能做什么

- 打 `@lark-find:` 加姓名、群名、拼音全拼或首字母，例如 `@lark-find:zs`、`@lark-find:产品`，实时列出飞书同事和你在的群。
- 同事显示「名字（部门）」；群显示「群名（群聊）」，后面带人数。
- 选中后，agent 收到 `@[张三（产品中心-增长组）](lark://user/ou_xxx)` 这样的上下文。你可以接着让它用 lark-cli 起草或发送消息。

## 安装

前提：

1. **Antigravity 2.x 桌面版**，并且你的账号开放了插件的 @ 菜单入口。这由 Antigravity 的服务端开关控制，装好后在对话框里打 `@`，看不到「飞书寻找」就说明还没开放。
2. **lark-cli**，已用你自己的身份登录：
   ```bash
   npm i -g @larksuite/cli
   lark-cli auth login
   ```
   需要通讯录搜索、群信息读取的权限。
3. **macOS 或 Linux**，系统自带 `python3`。

装插件只要一行，装好立刻生效，不用重启 Antigravity：

```bash
git clone https://github.com/ccchenhuohuo/antigravity-lark-find ~/.gemini/config/plugins/lark-find
```

插件会依次在 `~/.local/bin`、`/opt/homebrew/bin`、`/usr/local/bin`、nvm 的 node 目录和 PATH 里找 lark-cli。还是找不到时（菜单里提示「找不到 lark-cli」），把 `plugin.json` 里的 `command` 改成：

```json
"command": ["/usr/bin/env", "LARK_CLI=/你的/lark-cli/路径", "${PLUGIN_ROOT}/bin/lark-find", "context-provider"]
```

## 演示模式

录屏、截图时不想露出真实同事和群：

```bash
cd ~/.gemini/config/plugins/lark-find
cp demo/sample.json demo.json   # 只返回虚构数据
rm demo.json                    # 恢复真实搜索
```

## 隐私

- **只读**：只调用 lark-cli 的搜人、搜群和查群信息，插件本身不发任何消息。
- **不在本机存人员和群数据**：每次都实时问飞书。同一个词的结果只在插件进程内存里复用 2 分钟，群人数按群记 10 分钟；插件进程闲置 5 分钟后被 Antigravity 回收，这些也就没了。
- 插件数据目录里只有一个日志，记搜索词、条数和耗时，只有你自己能读。
- 你选中的同事或群，会作为上下文随消息发给 Antigravity 的模型。

## 已知限制

- 用的是 Antigravity 没有公开文档的插件接口（在 2.38 上摸清并验证，细节见 [docs/PROTOCOL.md](docs/PROTOCOL.md)），Antigravity 升级后可能失效。
- Antigravity 给每次搜索 10 秒，打字时还会取消旧的搜索，反应慢的插件会被重启。所以插件每次最多等 4 秒就回话：网络慢时先显示一部分结果，或者一行「飞书响应慢」，再搜一次就全了。
- 群人数要逐个查，第一次搜时可能还没有，稍后再搜就有。
- 分类前面的图标：Antigravity 只显示放在 Google 域名上的图片。默认用的是作者放在 Google Drive 上的公开图标。想换成自己的：把 `assets/lark-find-icon.png`（中灰，深浅两种主题下都看得清）传到你的 Google Drive，设成「知道链接的人可查看」，再把 `plugin.json` 里的 `iconUri` 改成 `https://lh3.googleusercontent.com/d/<文件 ID>`。

## 卸载

```bash
rm -rf ~/.gemini/config/plugins/lark-find
```

## English

**Lark Find** adds a `@lark-find:` entry to the Antigravity chat @ menu. Type a name, group name, pinyin or initials and it lists matching Feishu/Lark colleagues (with department) and the group chats you are in (with member count), searched live through [lark-cli](https://www.npmjs.com/package/@larksuite/cli). The selected person or group is handed to the agent as context, e.g. `@[Zhang San (Growth)](lark://user/ou_xxx)`.

- Install: `git clone https://github.com/ccchenhuohuo/antigravity-lark-find ~/.gemini/config/plugins/lark-find` (Antigravity hot-loads plugins). Requires Antigravity 2.x desktop with plugin context providers enabled for your account, `lark-cli auth login`, and `python3` on macOS/Linux.
- Read-only, nothing about people or chats is written to disk; results are reused in memory for 2 minutes.
- Built on Antigravity's undocumented context-provider protocol, documented in [docs/PROTOCOL.md](docs/PROTOCOL.md).
- The [70-second intro film](docs/demo.mp4) (in Chinese) shows two everyday uses: open a side question, @ a colleague and let the agent find the answer in your chat, then pass it back to the main session; or have the agent read a colleague's question and your code before drafting a reply that you confirm before it is sent.

## License

MIT
