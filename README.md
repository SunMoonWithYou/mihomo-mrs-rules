

# mihomo-mrs-rules

自动转换并同步 Clash / mihomo 分流规则为 MRS 格式的仓库。

规则源来自 [blackmatrix7/ios_rule_script](https://github.com/blackmatrix7/ios_rule_script)，已按产品/生态合并、去重，并拆分为域名与 IP 两部分，便于在 mihomo 中高效加载。

## 目录结构

所有规则文件位于仓库的 `mrs/` 目录：

```text
mrs/
├── Apple_Domain.mrs / Apple_IP.mrs
├── Microsoft_Domain.mrs / Microsoft_IP.mrs
├── Google_Domain.mrs / Google_IP.mrs
├── YouTube_Domain.mrs / YouTube_IP.mrs
├── Telegram_Domain.mrs / Telegram_IP.mrs
├── HBO_Domain.mrs / HBO_IP.mrs
├── Hulu_Domain.mrs / Hulu_IP.mrs
├── AppleTV_Domain.mrs / AppleTV_IP.mrs
├── Speedtest_Domain.mrs / Speedtest_IP.mrs
├── Spotify_Domain.mrs / Spotify_IP.mrs
├── AmazonPrimeVideo_Domain.mrs / AmazonPrimeVideo_IP.mrs
├── DiscoveryPlus_Domain.mrs / DiscoveryPlus_IP.mrs
├── Netflix_Domain.mrs / Netflix_IP.mrs
├── Whatsapp_Domain.mrs / Whatsapp_IP.mrs
├── Facebook_Domain.mrs / Facebook_IP.mrs
├── Twitter_Domain.mrs / Twitter_IP.mrs
├── OpenAI_Domain.mrs / OpenAI_IP.mrs
└── Gemini_Domain.mrs / Gemini_IP.mrs
```

> 并非每个规则都同时存在 `_IP.mrs`，若源规则中没有 IP-CIDR 条目，则只生成 `_Domain.mrs`。

## 规则分组说明

| 合并组    | 包含源规则                                                   |
| :-------- | :----------------------------------------------------------- |
| Apple     | Apple, AppleDaily, AppleDev, AppleFirmware, AppleHardware, AppleID, AppleMail, AppleMedia, AppleMusic, AppleNews, AppleProxy |
| Microsoft | Microsoft, MicrosoftEdge                                     |
| Google    | Google, GoogleDrive, GoogleEarth, GoogleFCM, GoogleSearch, GoogleVoice |
| YouTube   | YouTube, YouTubeMusic                                        |
| Telegram  | Telegram, TelegramNL, TelegramSG, TelegramUS                 |
| HBO       | HBO, HBOAsia, HBOHK, HBOUSA                                  |
| Hulu      | Hulu, HuluJP, HuluUSA                                        |
| 独立规则  | AppleTV, Speedtest, Spotify, AmazonPrimeVideo, DiscoveryPlus, Netflix, Whatsapp, Facebook, Twitter, OpenAI, Gemini |

同一组内的域名与 IP 均已去重。

## 在 mihomo 中使用

在 `rule-providers` 中按如下方式引用（URL 替换为你的实际地址）：

yaml

```
rule-providers:
  Apple_Domain:
    type: http
    behavior: domain
    format: mrs
    url: "https://raw.githubusercontent.com/SunMoonWithYou/mihomo-mrs-rules/main/mrs/Apple_Domain.mrs"
    path: ./ruleset/Apple_Domain.mrs
    interval: 86400

  Apple_IP:
    type: http
    behavior: ipcidr
    format: mrs
    url: "https://raw.githubusercontent.com/SunMoonWithYou/mihomo-mrs-rules/main/mrs/Apple_IP.mrs"
    path: ./ruleset/Apple_IP.mrs
    interval: 86400
```



在 `rules` 中使用：

yaml

```
rules:
  - RULE-SET,Apple_Domain,Apple
  - RULE-SET,Apple_IP,Apple,DIRECT
  - RULE-SET,Google_Domain,Proxy
  - RULE-SET,YouTube_Domain,YouTube
  - MATCH,DIRECT
```



> 注意：`_Domain.mrs` 必须用 `behavior: domain`，`_IP.mrs` 必须用 `behavior: ipcidr`，不可混用。

## 更新机制

- 规则由本地脚本定期拉取 blackmatrix7 最新 YAML 转换并推送到本仓库。
- 域名规则与 IP 规则分别转换，域名已清理尾部多余点号并去重。
- 源规则更新后，本仓库会随之更新，无需手动维护。

## 免责声明

本仓库仅提供规则格式转换与聚合，规则内容版权归原作者所有。请遵守当地法律法规，合理使用。
