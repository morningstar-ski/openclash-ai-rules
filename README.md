# OpenClash AI Rules

Service rules for OpenClash / Mihomo. Routing targets are chosen in the consuming configuration; these lists do not select nodes themselves.

## Active rule sets

- `ai.list` / `ai.yaml`: OpenAI, Anthropic, xAI, Perplexity, Copilot, other AI APIs, and shared authentication, verification and telemetry dependencies. Route to the AI group.
- `apple_ai.list` / `apple_ai.yaml`: Apple Intelligence and Siri dependencies. Their routing policy is maintained separately.
- `ai_direct.list` / `ai_direct.yaml`: Verified direct-accessible AI relay sites with overseas/Cloudflare IPs not covered by `cn_domain` / `cn_ip`. Route to `DIRECT` / `直连` before proxy/AI rules.
- `google_ai.list` / `google_ai.yaml`: compatibility files for existing consumers. Google AI uses the standard Google group. A dedicated US residential exit is not required by this rule-set policy.

The deployed MetaCubeX `google_domain` snapshot checked on 2026-12-10 covers all 49 explicit domains in `google_ai`; its four keyword rules are broader than those explicit domains. New configurations using that provider can omit `google_ai`. The compatibility files remain available so older consumers do not receive a missing-file error. Recheck coverage when changing upstream providers.

## Google routing migration

Remove `fcmtoken.googleapis.com`, `recaptcha.net`, and `34.8.0.0/16` from the AI rules. Google push, reCAPTCHA and Google IP fallback then follow the standard Google policy. reCAPTCHA is shared by many sites; a domain rule cannot choose an exit based on the page that embedded it. Validate AI sign-in and verification after migrating.

Keep existing LAN/direct exceptions first. Put YouTube and Google domain rules before `proxylite` and `ai`. YouTube stays first because the broad Google list also contains YouTube domains. The two explicit DNS IP rules avoid an earlier match in `proxylite`.

```yaml
rules:
  # Existing LAN/direct exceptions remain above this block.
  - RULE-SET,youtube_domain,🎥 YouTube
  - RULE-SET,google_domain,🔎 Google
  - IP-CIDR,8.8.8.8/32,🔎 Google,no-resolve
  - IP-CIDR,8.8.4.4/32,🔎 Google,no-resolve
  - RULE-SET,proxylite,🚀 默认代理
  - RULE-SET,apple_ai,🌀 美国故转
  - RULE-SET,ai,🧠 Ai
  # Other existing service rules follow.
  # Keep Google IP fallback after service domain rules and before final fallback.
  - RULE-SET,google_ip,🔎 Google,no-resolve
```

Remove the old `RULE-SET,google_ai,...` entry and its provider declaration from the persistent consumer configuration. Move the existing YouTube/Google domain entries rather than duplicating them. The fragment above is an ordering example, not a complete router configuration. Group choices, provider declarations, subscription credentials and node definitions remain in the consuming configuration.

## Scope notes

NVIDIA entries target AI/API endpoints. General NVIDIA driver, device-update and gaming domains are excluded. Shared third-party verification and telemetry domains can also affect non-AI sites that use those services.

## References

- [Antigravity FAQ](https://antigravity.google/docs/faq/): supported account regions; using a non-US region does not imply unrestricted worldwide availability.
- [Google published IP ranges](https://www.gstatic.com/ipranges/goog.json): includes `34.8.0.0/13`, which contains the removed `/16`.
- [Anthropic IP addresses](https://platform.claude.com/docs/en/api/ip-addresses): does not list the removed `/16` as an inbound API range.
