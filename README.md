# pihole-blocklists

Pi-hole v6 blocklist (ABP format).

## Adlist URL (raw)

```
https://raw.githubusercontent.com/freeforefrontai/pihole-blocklists/main/blocklist.txt
```

## Active Adlists (`adlists.txt`)

- StevenBlack hosts
- HaGeZi Ultimate (onlydomains)
- Bryantdl7 `dns-https-block.txt`
- sefinek `youtube.fork.txt`
- Custom `blocklist.txt` (this repo)

## Rules (`blocklist.txt`)

Uses native Pi-hole v6 ABP syntax (`||domain^` covers apex + all subdomains):

- `||sentinelone.net^` — SentinelOne (apex + all subdomains)
- `||gateway.zscaler.net^`, `||pac.zscaler.net^`, `||www.zscaler.com^`, `||mobile.zscaler.net^` — Zscaler ZIA only (`*.zpath.net` ZPA left untouched)
