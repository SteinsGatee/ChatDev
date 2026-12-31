<p><a href="https://github.com/OpenBMB/ChatDev/pull/779"><img src="fix.svg" width="816" alt="修复前保存再读取后附加信息为空，修复后完整保留"></a></p>

# ChatDev：保存再读取，工具调用的附加信息还在

[English](README.en.md) · [上游仓库](https://github.com/OpenBMB/ChatDev) · [上游说明](../README-zh.md) · [PR #779](https://github.com/OpenBMB/ChatDev/pull/779)

> ChatDev has several AI roles work through a task together. This is my fork, kept for one fix: saving a conversation and loading it again lost the extra information attached to every tool call.

ChatDev 让多个 AI 角色分工协作完成任务。这是我的分支，只为修一个问题：对话保存后再读取，每次工具调用附带的信息都会丢失。

| | |
| :-- | :-- |
| 上游状态 | [#779](https://github.com/OpenBMB/ChatDev/pull/779) 已提交，等维护者审核（2026-12-31） |
| 改了哪里 | [`entity/messages.py`](../entity/messages.py)，加了一个 6 行的方法，另加 2 项测试 · [看差异](https://github.com/OpenBMB/ChatDev/pull/779/files) |
| 影响 | 用 Gemini 模型，并且会保存、恢复对话的流程 |
| 测试 | 消息保存与读取的 2 项测试通过 |

## 为什么会出错

Gemini 调用工具时会附带一个签名 `gemini_thought_signature_b64`。读取对话的代码认得它，保存时却用了发给 OpenAI 的格式，那个格式里没有它的位置，于是一存就丢。

## 修复前后

保存一条带签名的工具调用，再读出来，看附加信息还剩什么。

| 修复前 | 修复后 |
| :-- | :-- |
| `{}` | `{'gemini_thought_signature_b64': 'AQID'}` |

## 怎么改的

保存对话改用新加的 `to_dict()`，有附加信息就一起存。发给 OpenAI 的 `to_openai_dict()` 没有动，请求内容和以前一样；没有附加信息的调用，存下来的格式也和以前一样。

## 自己试一下

需要 Python 3.12。

```sh
git clone --filter=blob:none --sparse https://github.com/SteinsGatee/ChatDev
cd ChatDev
git sparse-checkout add entity utils tests
pip install pytest
python3 -m pytest tests/test_message_serialization.py
```

仓库里图片和视频很多，这样只下载测试要用的代码。

## 这个仓库的分支

| 分支 | 内容 |
| :-- | :-- |
| `akuya` | 修复加上这页说明，默认显示 |
| `fix-message-tool-metadata` | 提交给上游的版本 |
| `main` | 上游原版 |

## 我给其他项目的修复

| 项目 | 修复 |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | 用 `--write-bytes` 输出字节时，进度条不再报错 |
| [dayjs](https://github.com/SteinsGatee/dayjs) | 严格模式判为无效的日期，换算后仍然无效 |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | 固定长度的列表，流式输出时不再提前报错 |
| [voltagent](https://github.com/SteinsGatee/voltagent) | 网页注释里的内容不再混进知识库 |
| [Leaflet](https://github.com/SteinsGatee/Leaflet) | 拖动地图后，标签不再伸到画面外 |

代码版权归 [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) 的作者所有，按[原许可证](../LICENSE)发布。更多我做的东西在[我的主页](https://github.com/SteinsGatee)。
