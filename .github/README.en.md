<p><a href="https://github.com/OpenBMB/ChatDev/pull/779"><img src="fix.svg" width="816" alt="Before the fix the metadata is empty after save and load; after it, the metadata is kept"></a></p>

# ChatDev: tool call metadata survives save and load

[中文](README.md) · [Upstream repository](https://github.com/OpenBMB/ChatDev) · [Upstream README](../README-zh.md) · [PR #779](https://github.com/OpenBMB/ChatDev/pull/779)

ChatDev has several AI roles work through a task together. This is my fork, kept for one fix: saving a conversation and loading it again lost the extra information attached to every tool call.

| | |
| :-- | :-- |
| Upstream status | [#779](https://github.com/OpenBMB/ChatDev/pull/779) submitted, waiting for review (2026-12-31) |
| What changed | [`entity/messages.py`](../entity/messages.py), one new 6-line method plus 2 tests · [See the diff](https://github.com/OpenBMB/ChatDev/pull/779/files) |
| Effect | Workflows that use Gemini models and save and restore their conversations |
| Tests | Both message save-and-load tests pass |

## Why it failed

When Gemini calls a tool, it attaches a signature, `gemini_thought_signature_b64`. The code that loads a conversation knows this field, but saving used the format meant for OpenAI, which has no place for it. The signature was lost on every save.

## Before and after

Save a tool call that carries a signature, load it, and look at what is left of the metadata.

| Before | After |
| :-- | :-- |
| `{}` | `{'gemini_thought_signature_b64': 'AQID'}` |

## The fix

Conversations are now saved with a new `to_dict()`, which includes the metadata when there is any. `to_openai_dict()` is unchanged, so requests to OpenAI look the same as before, and so do saved calls without metadata.

## Try it

You need Python 3.12.

```sh
git clone --filter=blob:none --sparse https://github.com/SteinsGatee/ChatDev
cd ChatDev
git sparse-checkout add entity utils tests
pip install pytest
python3 -m pytest tests/test_message_serialization.py
```

The repository holds many pictures and videos; these commands download only the code the test needs.

## Branches in this fork

| Branch | Contents |
| :-- | :-- |
| `akuya` | The fix plus this page, shown by default |
| `fix-message-tool-metadata` | The version sent upstream |
| `main` | The original code |

## My fixes to other projects

| Project | Fix |
| :-- | :-- |
| [tqdm](https://github.com/SteinsGatee/tqdm) | The progress bar no longer crashes with `--write-bytes` |
| [dayjs](https://github.com/SteinsGatee/dayjs) | A date rejected by strict parsing stays invalid afterwards |
| [langchainjs](https://github.com/SteinsGatee/langchainjs) | Fixed-length lists no longer fail early while streaming |
| [voltagent](https://github.com/SteinsGatee/voltagent) | HTML comments no longer leak into the knowledge base |
| [Leaflet](https://github.com/SteinsGatee/Leaflet) | Labels no longer run off the map after a pan |

The code belongs to the authors of [OpenBMB/ChatDev](https://github.com/OpenBMB/ChatDev) and keeps its [original licence](../LICENSE). More of my work is on [my profile](https://github.com/SteinsGatee).
