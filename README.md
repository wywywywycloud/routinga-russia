# RoutingA Russia

A RoutingA profile for v2rayA. Russian domains and IPs generally go direct. Explicit exceptions and all remaining traffic use the proxy.

**[Download the raw configuration](https://raw.githubusercontent.com/wywywywycloud/routinga-russia/main/routinga-ru.txt)** · [View the rules](routinga-ru.txt)

## Routing policy

The first matching rule wins.

1. Recognized BitTorrent traffic goes direct.
2. The service and domain exceptions use the proxy. These include Google, YouTube, Telegram (including its listed IP ranges), WhatsApp, selected Russian services and the `.ua` zone.
3. `geosite:category-ru`, `geoip:ru`, `1018213540.rsc.cdn77.org` and `bitrix.info` go direct.
4. Local hostnames and LAN addresses go direct through `geosite:private` and `geoip:private`.
5. Everything else uses `default: proxy`.

The [service overrides](routinga-ru.txt#L19) cover 46 suffixes outside `.ru` and `.su` for Yandex, Yango, VK, Mail, OK, Ozon and Wildberries. Four additional entries cover MAX and shared call and media endpoints (`max.ru`, `oneme.ru`, `calls.okcdn.ru`, `iv.okcdn.ru`). These rules apply even when a name resolves to a Russian IP.

Each suffix matches the name itself and its subdomains. For example, `vk.com` and `id.vk.com` match the same rule. A name such as `notvk.com` continues to the next rule. A connection identified only by IP cannot use a domain override.

`direct` uses the device's normal ISP connection. It provides a Russian exit IP only when that connection already exits in Russia.

## Requirements and installation

- v2rayA with RoutingA support and a connected proxy available as `proxy`.
- A compatible `geosite.dat` with `category-ru`, `private` and the service categories in the profile, plus `geoip.dat` with `ru` and `private`.
- For transparent traffic, enable traffic sniffing so the core can recognize domains when available.

1. Export your existing rules if you want a backup.
2. Open the main **Settings → RoutingA rules** editor. Import `routinga-ru.txt`, or replace the entire editor contents with the raw file, then save.
3. Set the rule port's routing mode to **RoutingA**.
4. If using transparent proxying, configure it to follow the rule port's routing mode.

Use the main RoutingA editor: a custom inbound's separate rule editor ignores `default:`.

## Updates and scope

This file is a static profile. Review the exceptions when updating geodata, as the categories can change.

To override both domain and IP routing, place a rule such as `domain(domain: example.ru) -> proxy` above the first IP rule.

With `IPOnDemand`, the core can resolve names to evaluate IP rules. Built-in v2rayA rules added before user rules retain their priority.

## Sources and validation

| Source | Pinned revision | Commit date (UTC) |
| --- | --- | --- |
| [v2fly/domain-list-community: category-ru](https://github.com/v2fly/domain-list-community/blob/bcea25493ed28c387660fe49ce1ceb242d2efca0/data/category-ru) | `bcea25493ed28c387660fe49ce1ceb242d2efca0` | 2026-09-25 |
| [itdoginfo/allow-domains: Russia/inside](https://github.com/itdoginfo/allow-domains/blob/949e4dee2e5285156755884994b6b6c1659828b4/Russia/inside-raw.lst) and [Russia/outside](https://github.com/itdoginfo/allow-domains/blob/949e4dee2e5285156755884994b6b6c1659828b4/Russia/outside-raw.lst) | `949e4dee2e5285156755884994b6b6c1659828b4` | 2026-09-21 |

The service overrides were cross-checked against the [Yandex](https://github.com/v2fly/domain-list-community/blob/2c22408bf551d648cad456c14499ca7a508e8952/data/yandex), [Mail and VK](https://github.com/v2fly/domain-list-community/blob/2c22408bf551d648cad456c14499ca7a508e8952/data/mailru-group) and [e-commerce](https://github.com/v2fly/domain-list-community/blob/2c22408bf551d648cad456c14499ca7a508e8952/data/category-ecommerce-ru) lists.

The profile passed 156 TCP routing checks on an isolated OpenWrt 25.12.5 VM running v2rayBLISC 2026.12.25-r2. The tests saved the file through the v2rayA API and used the rule-based SOCKS port with controlled DNS and separate direct and proxy receivers. They covered all 50 suffixes, subdomains, near misses, Russian and foreign IPs, LAN traffic and Telegram IPv4 and IPv6 ranges. Public service availability depends on your network.

## License and attribution

Original configuration and documentation are provided under the [MIT License](LICENSE). Source attribution and the preserved v2fly license notice are in [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
