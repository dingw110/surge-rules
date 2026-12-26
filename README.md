# Surge Rules

Personal Surge external rule sets. Files contain rule lines only (no policy column); the policy is chosen where the `RULE-SET` is referenced.

## Rule sets

| File | Suggested policy | Scope |
| --- | --- | --- |
| `rules/claude.list` | `美国Comcast家宽-Webshare` (with `extended-matching`) | Claude / Anthropic and related login, verification and payment domains; must stay first in `[Rule]` |
| `rules/ai-extra.list` | `AI` | Gemini (8 rules) and Microsoft Copilot (2 rules); place before `Global.list` and the Microsoft rules |
| `rules/bambulab.list` | `DIRECT` | Bambu Lab 3D printers, Bambu Handy, MakerWorld and camera P2P streaming |
| `rules/apns.list` | `APNs` | Apple Push Notification service; place before the Apple rules |
| `rules/us-sensitive.list` | `家宽` | Broad US sensitive/account services, excluding existing dedicated strategy groups and video/download-heavy services |
| `rules/us-banks.list` | `家宽` | Focused US banks, brokerages, cards and payments |
| `rules/us-finance.list` | `家宽` | US banks, cards, payments, US mobile/account services |
| `rules/binance.list` | `DIRECT` or selected crypto policy | Binance and related services |
| `rules/japan-services.list` | `Japan` | ANA, Toyota Wallet, LINE, CUniq (`www.cuniq.jp`), IFMobile (`www.ifmobile.jp`) |
| `rules/monzo.list` | `United Kingdom` | Monzo UK |
| `rules/pikpak.list` | `PikPak` | PikPak |

## Overlap between the US lists

`us-sensitive.list`, `us-banks.list` and `us-finance.list` overlap, but none fully contains another (compared by exact rule line):

- `us-sensitive.list`: 223 rules. 111 also appear in `us-banks.list` or `us-finance.list`; 112 are unique to it (identity, shopping, travel, insurance, government, etc.).
- `us-banks.list`: 117 rules, 101 of them also in `us-sensitive.list`; 16 are only here.
- `us-finance.list`: 172 rules, 65 of them also in `us-sensitive.list`; 107 are only here.
- `us-banks.list` and `us-finance.list` share 56 rules.

Referencing `us-sensitive.list` alone does not cover every bank or finance rule. Rules match top to bottom, so when several of these lists are referenced, the earlier `RULE-SET` wins for shared entries.

## Usage

Raw GitHub links:

```ini
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/claude.list,美国Comcast家宽-Webshare,extended-matching
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/ai-extra.list,AI
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/bambulab.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/apns.list,APNs
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/us-sensitive.list,家宽
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/us-banks.list,家宽
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/us-finance.list,家宽
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/binance.list,DIRECT
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/japan-services.list,Japan
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/monzo.list,"United Kingdom"
RULE-SET,https://raw.githubusercontent.com/dingw110/surge-rules/main/rules/pikpak.list,PikPak
```
