# surge-rules

Personal Surge rule sets for requests that fall through to FINAL.

- `proxy.list` — classified as proxy, referenced with policy 主切换
- `direct.list` — classified as direct, referenced with policy DIRECT

Workflow: Muse monitors FINAL hits on Mac/iPhone Surge, recommends a classification, the owner decides, then the rule is committed here and Surge refreshes the external resource.
