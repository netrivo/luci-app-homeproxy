# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

`luci-app-homeproxy` is an ImmortalWrt/OpenWrt LuCI app that drives sing-box as a transparent proxy client and/or server. There is no compiled code: `htdocs/` installs to `/www/`, `root/` installs to `/`. Backend scripts are [ucode](https://ucode.mein.io/) (`.uc`, and `.ut` for templates), not JavaScript, despite the similar syntax.

## Branches

This is a fork (`origin`) of `immortalwrt/homeproxy` (`upstream`). `main` is the fork's own version and the one to build from; `master` mirrors upstream and must not get fork commits. Take upstream updates by merging `master` into `main`. Base pull requests for upstream on `upstream/dev`, without fork-only files such as this one.

## Commands

There is no test suite or linter. CI (`.github/workflows/build-ipk.yml`) only builds packages.

```sh
# Build a standalone package into .github/ (first arg: apk | ipk; second arg "release" uses PKG_VERSION
# from the Makefile, which is not currently defined there; anything else gives <epoch>~<sha>)
# Needs po2lmo, plus apk-tools v3 (apk) or ipkg-build (ipk) on PATH; the CI workflow shows how to get them
fakeroot bash .github/build-ipk.sh ipk

# Build in an OpenWrt buildroot, with this repo checked out under package/
make package/luci-app-homeproxy/compile V=s

# Regenerate po/ after changing _('...') strings; run from the repo root.
# Uses ../luci if present, otherwise downloads the scan scripts
bash .github/rescan-translation.sh

# Refresh the bundled lists in root/etc/homeproxy/resources (needs gh and jq)
bash .github/update-geodata.sh

# Syntax-check a LuCI view (plain `node --check` rejects the top-level `return`)
node -e 'new Function(require("fs").readFileSync(process.argv[1],"utf8"))' htdocs/luci-static/resources/view/homeproxy/client.js
```

Real verification needs a router, because the scripts depend on `uci`, `ubus`, `fw4` and `luci.http`. After copying files over:

```sh
ucode -S /etc/homeproxy/scripts/generate_client.uc && sing-box check --config /var/run/homeproxy/sing-box-c.json
utpl -S /etc/homeproxy/scripts/firewall_post.ut     # print the generated nft rules
/etc/init.d/homeproxy restart                       # logs: /var/run/homeproxy/{homeproxy,sing-box-c,sing-box-s}.log
killall -HUP rpcd                                   # after changing the rpcd plugin or ACL
```

The package metadata is duplicated: dependencies, description and the `/etc/homeproxy/...` files kept across upgrades live in both `Makefile` and `.github/build-ipk.sh`. Change both.

## Architecture

Everything flows from the UCI config `/etc/config/homeproxy`:

1. **LuCI views** (`htdocs/.../view/homeproxy/{client,node,server,status}.js`) edit UCI. Shared helpers are in `htdocs/luci-static/resources/homeproxy.js` (required as `hp`).
2. **`root/etc/init.d/homeproxy`** reloads on UCI change (a reload is a full stop and start). It runs the generators, validates with `sing-box check`, writes dnsmasq snippets, sets up ip rules/routes and the TUN device, starts sing-box under procd (in ujail when possible), then runs the firewall scripts and `fw4 reload`.
3. **`generate_client.uc` / `generate_server.uc`** turn UCI into `/var/run/homeproxy/sing-box-{c,s}.json`. Client and server are separate sing-box instances.
4. **`firewall_pre.uc`** writes `fw4_forward.nft` and `fw4_input.nft` (accept rules); **`firewall_post.ut`** renders `fw4_post.nft` (sets and redirect/tproxy/tun chains). fw4 picks these up through includes registered in `root/etc/uci-defaults/luci-homeproxy`.

Other backend pieces: `root/usr/share/rpcd/ucode/luci.homeproxy` is the ubus object the views call through `rpc.declare`; `homeproxy.uc` is the shared ucode library (imported as `'homeproxy'` by sibling scripts, by absolute path in the `.ut` template).

### Two configuration models

`routing_mode` splits almost every component:

- **Preset modes** (`bypass_mainland_china`, `gfwlist`, `proxy_mainland_china`, `global`) use `config.main_node` / `main_udp_node`, with fixed tags such as `main-out`, `main-udp-out`, `main-dns` and `china-dns`. Much of the traffic split happens in nftables and dnsmasq, using `resources/*.txt`.
- **`custom`** ignores `main_node` and uses `routing.default_outbound` plus the user-defined `routing_node`, `routing_rule`, `dns_server`, `dns_rule` and `ruleset` sections. Tags are derived from the UCI section name: `cfg-<name>-out`, `-dns`, `-rule`.

In `generate_client.uc` these are the `!isEmpty(main_node)` and `!isEmpty(default_outbound)` branches. `proxy_mode` (`redirect`, `redirect_tproxy`, `redirect_tun`, `tun`) is independent of this, and is tested by substring match (`/redirect/`, `/tproxy/`, `/tun/`) in both the generator and the firewall scripts.

### Server outbounds

Server traffic leaves the router unmarked by default, so the client's nft output rules proxy it like any other local traffic. A server section with `outbound_node` instead gets its own outbound in `sing-box-s.json`, marked with `self_mark` so the client leaves it alone; private addresses still go direct, and a missing node means reject rather than fallback. Node-to-outbound conversion (`generateOutbound`, `generateEndpoint`) is shared by both generators through `homeproxy.uc`.

### Things that must change together

- **A new option**: the view, the generator, and the default in `root/etc/config/homeproxy` if it needs one.
- **A removed, renamed or moved option**: also `migrate_config.uc`, which runs once per install/upgrade through uci-defaults and has to accept configs from any older version. sing-box deprecations usually land here.
- **Share-link parsing** is implemented twice: `parseShareLink` in `node.js` (manual import) and `parse_uri` in `update_subscriptions.uc` (subscriptions).
- **nft chains and sets** added in `firewall_post.ut` must be added to the hardcoded cleanup lists in `stop_service`.
- **Ports, marks and the TUN name** come from the `infra` section, with fallback defaults repeated in the init script, the generator and the firewall scripts.
- **Resource lists** are fetched by both `update_resources.sh` (on the router) and `.github/update-geodata.sh` (bundled copies).
- **Files or ubus methods newly used by the frontend** may need an entry in `root/usr/share/rpcd/acl.d/luci-app-homeproxy.json`. Files sing-box reads or writes need a jail mount in the init script.

### Conventions worth knowing

- Generators write out every possible field and rely on `removeBlankAttrs` to drop `null` and empty strings. UCI values are strings, so use `strToBool` (returns `true` or `null`, never `false`), `strToInt` (`0` becomes `null`) and `strToTime` (appends `s`).
- The literal string `'nil'` means "unset" in UCI; `isEmpty()` treats it as empty.
- Subscription nodes carry a `grouphash` (MD5 of the URL without its fragment) and use the MD5 of their label as section name. Nodes without `grouphash` are user-created and are never touched by updates.
- Views hide options according to `singbox_get_features`: sing-box build tags (`with_quic`, `with_utls`, ...) plus `hp_has_*` system checks.
- Commits follow `type(scope): summary`, e.g. `fix(generator/client): ...`, `feat(client): ...`, `fix(subscribe): ...`, `chore(po): ...`.
