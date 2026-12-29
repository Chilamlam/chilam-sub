# chilam-sub

Personal free node subscription (mihomo / Clash Meta YAML).

- `sub.yaml`: Asian free nodes from public GitHub aggregators, delay-tested
  (3 rounds against https://cp.cloudflare.com/generate_204), plus own
  Cloudflare WARP nodes in a fallback group.
- Rules: GEOIP,CN,DIRECT; everything else via node selection.

Free nodes die quickly; re-test before relying on them.
