# A live poll for a nonprofit session

The useful decision in a live session is small: publish a named answer, then show how many people are still present. This example keeps that decision in `run_poll`, while the `PollRequest` dataclass makes the request shape explicit for a Python service.

Infrai supplies the realtime channel, publish, token, and presence calls behind one key, so the service can keep its domain code short while the browser receives a scoped token rather than a server credential.

## Follow the event

`run_poll.py` models a donor or volunteer coordinator asking one question. It creates `nonprofit-session`, publishes the selected `training` option, and reads the current audience. With `INFRAI_API_KEY` set, run:

```bash
export INFRAI_API_KEY=your-key
python3 -m venv .venv
.venv/bin/python -m pip install -e . pytest
.venv/bin/python run_poll.py
```

The expected line is:

```text
Published donor-priority on nonprofit-session; participants=3
```

The client sends `POST` for writes and `GET` for presence, reads the `{ok, data, error, metadata}` envelope before treating a response as successful, and retries transient rate responses with backoff. `issue_token` is available when a browser needs a client-scoped subscription token.

## Check the business rule

The focused test proves the meaningful behavior: the chosen answer must be one of the declared options, then the service publishes it and reports the live member count. No network is needed for this check:

```bash
.venv/bin/python -m pytest -q
```

The reusable code lives in `src/poll_service.py`; it is intentionally one module because the example has one concept: turning a session answer into a visible realtime result.

## Going to production: Nonprofit Live Poll Python

Quick start is above. For a real deployment you'll also need: The details below apply to Nonprofit Live Poll Python.

**Account & key**

**Nonprofit Live Poll Python:** Sign in once at the [Infrai console](https://infrai.cc) for a key; the same key and wallet span every capability, from any language over HTTP. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Nonprofit Live Poll Python: Realtime**
- **Nonprofit Live Poll Python:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.
