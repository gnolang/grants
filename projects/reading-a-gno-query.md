# Reading a Gno query, one layer at a time

- GitHub [@tianchuan2017](https://github.com/tianchuan2017)
- Email tian.chuan@columbia.edu
- [Chuan Tian](https://www.linkedin.com/in/chaosmostian) · [Reporting](https://www.coindesk.com/author/chuan-tian) · [X](https://x.com/Chaosmos_sst)

## Project summary

I tried the counter example in the [JSON state guide](https://docs.gno.land/builders/query-state-api/) against rpc.gno.land. HTTP gave me a 200. Inside the envelope I got `/vm.InvalidPkgPathError`. For a moment I wondered whether I had encoded the bytes wrong. Changing only the package path to `gno.land/r/sys/users` gave me 54 entries.

I want a new builder to be able to answer that question on their own, in English or Chinese, before they change their code. I’m asking for **US$2,400 over four weeks** to publish a small set of annotated responses, a local checker and two short lessons that use them. I’ll offer the maintainers a documentation patch linking the working example and explaining which environment each example expects.

### Goals and deliverables

The first lesson starts with the counter query above. The second follows one entry from a successful package query into the JSON representation and shows the limits of what a caller can infer from a name and a value. A builder can work offline using saved examples or repeat a read against a network of their choice.

Draft specification

1. Record an endpoint label, chain ID checked via status, UTC capture time, path, query and transport separately from the response. Keep a zero response height as reported, without assigning the observation to a block.
2. Read a saved ABCI JSON reply locally. Report the first layer that needs attention, the field path, the original error type where present, and a short next step. Preserve identifiers verbatim in both languages. Example for a missing package: “先看当前节点连的是哪条链，再确认这个包是否已在该链部署。” The checker will never assume a particular installation from a package name.
3. Ship at least 16 small fixtures covering transport/RPC failures, missing packages, missing or malformed payloads, shape mismatches and successful replies. Mark edits and synthetic cases. Trim large payloads in teaching copies and keep a script for collecting public examples. No wallet, credentials or signing involved.
4. Publish the Python command, tests and reproducible instructions under MIT and original lessons under CC BY 4.0. An offline test checks expected diagnostic codes and both translations. An optional live smoke test compares shapes, not fixed name counts.

### Impact on gno.land’s developer ecosystem

The artifact I’d most like to see reused is a tiny bug report. A Chinese-speaking developer can paste the chain ID, package, query and exact failing field into an English issue without having to translate a stack trace. A documentation maintainer can replay the same fixture when the JSON guide changes. I’ll run a short remote walkthrough, invite five builders to try an unseen example and report how many identified the first failing field without help, including the sample size and failures.

### Timeline and milestones

- Week 1 · $600. Open the public tracker, document the response layers and publish the first eight fixtures with source notes. Reproduce one working and one missing path from a clean shell.
- Weeks 2–3 · $1,200. Release the checker, at least 16 cases and paired English/Chinese lessons. A single offline command should pass every case on a clean Python 3 installation with no third-party packages.
- Week 4 · $600. Run the walkthrough, publish anonymized findings and fixes, submit the upstream documentation change and tag a release. Acceptance depends on delivering the patch, not on an upstream merge.

I’ll track each milestone with a public issue and post a weekly update with the exact commands to run. The budget covers development, bilingual writing and testing.

## Contributions or related work for gno.land (if applicable)

This is my first Gno proposal. Here is the small check I ran on 27 December 2026. I used the same [URI transport](https://docs.gno.land/resources/rpc-endpoints/) and `vm/qpkg_json` for five paths on rpc.gno.land. The counter, demo/boards and gnoland/home paths returned the typed error above. The sys/users and gnoland/blog replies decoded to 54 and 32 entries respectively. Those are observations on that endpoint, not expected values for future runs.

To repeat two reads, save the Python below as `read_pkg.py` and run:

```sh
for name in demo/counter sys/users; do
  data=$(printf 'gno.land/r/%s' "$name" | od -An -tx1 | tr -d ' \n')
  curl -fsSG 'https://rpc.gno.land/abci_query' --data-urlencode 'path="vm/qpkg_json"' --data-urlencode "data=0x$data" -o "${name##*/}.json"
done
python3 read_pkg.py counter.json users.json
```

This pilot handles the envelopes in those five captures. Malformed input handling and the teaching material are part of the proposed work.

```python
import base64, json, sys

def explain(r):
    if r.get('error'):
        return 'RPC error / RPC 调用出错'
    b = r.get('result', {}).get('response', {}).get('ResponseBase') or {}
    if b.get('Error'):
        return 'VM reported / 节点返回 ' + b['Error']['@type']
    if not b.get('Data'):
        return 'No payload / 缺少返回数据'
    p = json.loads(base64.b64decode(b['Data']))
    if not isinstance(p.get('names'), list) or not isinstance(p.get('values'), list):
        return 'Unexpected package / 未识别的包结构'
    if len(p['names']) != len(p['values']):
        return 'Length mismatch / 名和值的数量不符'
    return f"Package entries / 包条目数 {len(p['names'])}"

for path in sys.argv[1:]:
    with open(path) as f:
        print(path, explain(json.load(f)))
```

## Why are you and your team well-suited for this project?

I’m Chuan Tian, working independently in Hangzhou. I studied journalism at Columbia, reported for CoinDesk and later worked on ecosystem development at the NEAR Foundation in Asia, including grant review and hackathons. I went on to lead Asia for Botanix Labs. As a reporter I had to leave a trail back to the source. As an ecosystem operator I saw how easily that trail disappears when a question gets relayed between a local chat group and a developer overseas. I’ll do the Python work, writing, testing and session myself.

## Referrals or examples of past work

- [Agent Credit Bureau](https://github.com/tianchuan2017/agent-credit-bureau) — a small scoring project where the inputs behind a decision matter.
- [Gas-Aware DeFAI](https://github.com/tianchuan2017/gas-aware-defai) — a prototype that makes the decision to skip an action visible.

