# Gnoland Onyx Peers

**Height:** 2118164
**Peers:** 37

Last updated: 2026-12-25 17:33 UTC | Verified: 37/48

## How we collect peers

Every 6 hours, peer addresses are gathered from our node and public RPCs.
Each peer is then TCP-probed to confirm it is actually reachable.
Only peers that pass this check are included in the list below.

## Adding peers to your node

```bash
PEERS="g1f6qfdypnw8l4ajrlq9dl48m96alt8qdrfq7dtt@0.0.0.0:26656,g1zjxshnsanpkn5en0ajy35upk98mctyjt6xs3yr@0.0.0.0:26656,g13huq7y4cg6s3v9n7lscdvkucxysxc0utfs54pp@0.0.0.0:26656,g1trep88l2yex6rlklzw52zf6hhj7dcgfr4jw06h@0.0.0.0:26656,g1kqlwu55j9wcjl85pgds2hm8v867wycpx6dgamf@45.13.234.58:26656,g10jrjsyzgm4p0hy6ewd5lkt9ztsx48lqpy6zk0q@0.0.0.0:28656,g17537c8pzk3y4gtam8jvk4tf8jcavy80n2zax5w@95.216.98.122:54656,g15uh4xpkdhdc94gakkke2fp9svf7k4dqcf75jcl@95.111.238.100:26656,g10y5062yujmr7wjf2eqqrnfzpv8c52x6epf3yf5@185.16.39.172:59656,g1x5mlj5ava0dw9vkf4j6admjlzswm6f06p44krn@100.24.196.77:26656,g14w2y3wfcgeap855wnw29jp5d7frg5hnegajl9y@65.108.227.218:32556,g1vcua8y0pycjmcg5fvu2hh3azen5nf0p2smrqzs@135.181.216.107:26656,g1qd89xft0s9y94a83t2tt9llmu0ngv437fcu5l8@5.104.86.8:26656,g19qnsa04z6mk2r9rfrmhumhh39as4ddpnaugeaa@145.79.8.163:32556,g1h99l0phqu3wus5nq8qv778x0frxa6r4n2anl8z@176.9.3.249:28656,g10869qdcxxsrsjqr2w4lzkutgamj9l5sr4la4rg@95.217.73.212:54656,g1wfu406mz57cv2cq68agrkefd4g6pw0ew4kyvlu@65.109.50.163:54656,g1d0h0yuytu3c5dq2rp6hck8aeeuclaux0j3zuvd@44.196.164.168:26656,g10s3cw8kv05zx338tkcsx438sm5p5dwmfa6jgy4@65.109.124.135:54656,g1fkenv95pqswdm83fereter3tr384cfdkyhaxrh@65.108.128.168:26656,g1hk80m9u224ts3xtd0l585hh07hv8rszh0flm23@134.119.194.139:26756,g127693c4903xscl2mhyt85mgr88vkprfrn6d7u0@185.133.48.217:26656,g17pujqhhnkxknjas3fteuxq6l7w8kzueq0eahkd@148.72.141.245:26672,g1nsdrjse7jpdzplyft0jz4px8l0uuus4mccptts@195.201.106.244:27656,g1enctk225g4d8v0gcqtmx4cl6tdham47p5gdyw0@88.198.46.55:38656,g1f0rqz8h3cf4gsq78cnncsfwac2ssf4cak4n95n@207.180.207.177:26656,g1z6npzw8p27gklxzzccsx4gq6kxkc8ve5xwatxu@52.57.210.177:26656,g1f95jxjxnmegszr8ut7c38uhvjycjj2hjrpw5ds@185.253.116.148:32556,g1s3h3pjnp08dswnsvgtmx80v6jfnhn8p6wt37qm@148.251.2.253:36656,g1dqqmysnfv38adpm8vhaurc7w48gz00y6hm65nd@0.0.0.0:26656,g1ax8w67f07gq7kfhx48akhj820n9l0uumwnqy3k@65.108.198.182:26656,g1qkvmqn7wp6ch76zg5ady7ppgngjylhd7uucp87@0.0.0.0:26656,g1vp8jzr2cr70xtcxlretm4xutvwujlpdsm89zrv@149.50.96.58:41696,g1kwcns3j40m6ktw3ewhwlv4jk6dq8zrl33qx37v@116.202.156.139:26756,g1qss40s3c30f02z7vu52welzxmugwgrh5nzhnp2@0.0.0.0:26656,g1grq5zswt0dlwwe7clr4359w70k2ewgse0gcwck@34.247.2.14:26656,g13jnv6s5kg98ucytee0yyrcpgzkfqfsr5washk2@37.27.127.145:54656"

cd ~/gno-onyx/gnoland-data
gnoland config set p2p.persistent_peers "$PEERS" --config-path config/config.toml
```

Onyx seeds:

```bash
gnoland config set p2p.persistent_peers "g1x5mlj5ava0dw9vkf4j6admjlzswm6f06p44krn@seed-1.onyx.testnets.gno.land:26656,g1grq5zswt0dlwwe7clr4359w70k2ewgse0gcwck@seed-2.onyx.testnets.gno.land:26656" --config-path config/config.toml
```

## Peer Details

- `g1f6qfdypnw8l4ajrlq9dl48m96alt8qdrfq7dtt@0.0.0.0:26656  # Santala-Research`
- `g1zjxshnsanpkn5en0ajy35upk98mctyjt6xs3yr@0.0.0.0:26656  # Kromo127`
- `g13huq7y4cg6s3v9n7lscdvkucxysxc0utfs54pp@0.0.0.0:26656  # gno-core-rpc-private-i-0052e47ebf0c551a6`
- `g1trep88l2yex6rlklzw52zf6hhj7dcgfr4jw06h@0.0.0.0:26656  # VinjanInc`
- `g1kqlwu55j9wcjl85pgds2hm8v867wycpx6dgamf@45.13.234.58:26656  # henrystage`
- `g10jrjsyzgm4p0hy6ewd5lkt9ztsx48lqpy6zk0q@0.0.0.0:28656  # Fluxen`
- `g17537c8pzk3y4gtam8jvk4tf8jcavy80n2zax5w@95.216.98.122:54656  # test`
- `g15uh4xpkdhdc94gakkke2fp9svf7k4dqcf75jcl@95.111.238.100:26656  # tanjira`
- `g10y5062yujmr7wjf2eqqrnfzpv8c52x6epf3yf5@185.16.39.172:59656  # ZeycaNode`
- `g1x5mlj5ava0dw9vkf4j6admjlzswm6f06p44krn@100.24.196.77:26656  # gno-core-pubseed-1`
- `g14w2y3wfcgeap855wnw29jp5d7frg5hnegajl9y@65.108.227.218:32556  # NodesHub-gnoland-main`
- `g1vcua8y0pycjmcg5fvu2hh3azen5nf0p2smrqzs@135.181.216.107:26656  # testovich`
- `g1qd89xft0s9y94a83t2tt9llmu0ngv437fcu5l8@5.104.86.8:26656  # brilliantnodes`
- `g19qnsa04z6mk2r9rfrmhumhh39as4ddpnaugeaa@145.79.8.163:32556  # NodesHub-gnoland-rpc`
- `g1h99l0phqu3wus5nq8qv778x0frxa6r4n2anl8z@176.9.3.249:28656  # HazenOnyxRPC`
- `g10869qdcxxsrsjqr2w4lzkutgamj9l5sr4la4rg@95.217.73.212:54656  # Perfect-nodes`
- `g1wfu406mz57cv2cq68agrkefd4g6pw0ew4kyvlu@65.109.50.163:54656  # test`
- `g1d0h0yuytu3c5dq2rp6hck8aeeuclaux0j3zuvd@44.196.164.168:26656  # gno-core-sentry-1`
- `g10s3cw8kv05zx338tkcsx438sm5p5dwmfa6jgy4@65.109.124.135:54656  # test`
- `g1fkenv95pqswdm83fereter3tr384cfdkyhaxrh@65.108.128.168:26656  # CroutonDigital`
- `g1hk80m9u224ts3xtd0l585hh07hv8rszh0flm23@134.119.194.139:26756  # bigvelia14t-3`
- `g127693c4903xscl2mhyt85mgr88vkprfrn6d7u0@185.133.48.217:26656  # QuantumValidators`
- `g17pujqhhnkxknjas3fteuxq6l7w8kzueq0eahkd@148.72.141.245:26672  # Cumulo-RPC-Onyx`
- `g1nsdrjse7jpdzplyft0jz4px8l0uuus4mccptts@195.201.106.244:27656  # ubik-capital`
- `g1enctk225g4d8v0gcqtmx4cl6tdham47p5gdyw0@88.198.46.55:38656  # BonyNode`
- `g1f0rqz8h3cf4gsq78cnncsfwac2ssf4cak4n95n@207.180.207.177:26656  # TheGoodEscobar`
- `g1z6npzw8p27gklxzzccsx4gq6kxkc8ve5xwatxu@52.57.210.177:26656  # gno-core-sentry-3`
- `g1f95jxjxnmegszr8ut7c38uhvjycjj2hjrpw5ds@185.253.116.148:32556  # nodeshub-seed`
- `g1s3h3pjnp08dswnsvgtmx80v6jfnhn8p6wt37qm@148.251.2.253:36656  # zardozmonopoly`
- `g1dqqmysnfv38adpm8vhaurc7w48gz00y6hm65nd@0.0.0.0:26656  # KalpaTech`
- `g1ax8w67f07gq7kfhx48akhj820n9l0uumwnqy3k@65.108.198.182:26656  # MictoNode`
- `g1qkvmqn7wp6ch76zg5ady7ppgngjylhd7uucp87@0.0.0.0:26656  # n1stake`
- `g1vp8jzr2cr70xtcxlretm4xutvwujlpdsm89zrv@149.50.96.58:41696  # HusoNode`
- `g1kwcns3j40m6ktw3ewhwlv4jk6dq8zrl33qx37v@116.202.156.139:26756  # AviaOne`
- `g1qss40s3c30f02z7vu52welzxmugwgrh5nzhnp2@0.0.0.0:26656  # gno-core-privseed`
- `g1grq5zswt0dlwwe7clr4359w70k2ewgse0gcwck@34.247.2.14:26656  # gno-core-pubseed-2`
- `g13jnv6s5kg98ucytee0yyrcpgzkfqfsr5washk2@37.27.127.145:54656  # corenode`

---
*Auto-generated by Apollo Validator*
