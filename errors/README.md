# Error Catalog — urirun-connector-work

Consumer error catalog required by `wellmanifest/logs` for `urirun-connectors/urirun-connector-work` (`work://`).

## Operational Error Surface

| Exception | Source | Summary |
| --- | --- | --- |
| `WorkGateUnavailable` | `urirun_connector_work/ticket_source.py` | Raised in hard mode when `work://` is unavailable and the worker must stop. |
| `SystemExit` | `urirun_connector_work/core.py`, `koru_shim.py`, `scripts/run_signal_ticket_e2e.py` | Propagates CLI exit status codes. |

## Runbook Registration Rule

Whenever `urirun-connector-work` introduces a custom structured error code `{CODE}`, register it in this catalog with a matching `errors/{CODE}.md` runbook.
