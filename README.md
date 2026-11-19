# A live poll for a nonprofit session

The real decision in a live session is small. Publish a named answer, then show who's still in the room. This example keeps that logic in `run_poll`. The `PollRequest` dataclass makes the request shape explicit for a Python service, so I'm not debugging dict keys at 2am.

Infrai puts the realtime channel, publish, token, and presence calls behind one key. That keeps my domain code short. The browser gets a scoped token instead of my server credential. As a one-person shop, less infra code means more feature time.

## Follow the event

`run_poll.py` models a donor or volunteer coordinator asking one question. It creates `nonprofit-session`, publishes the selected `training` option, and reads the current audience. With `INFRAI_API_KEY` set, run:

```bash
export INFRAI_API_KEY=your-key
python3 -m venv .venv
.venv/bin/python -m pip install -e . pytest
.venv/bin/python run_poll.py
```

Expected output:

```text
Published donor-priority on nonprofit-session; participants=3
```

The client sends `POST` for writes and `GET` for presence. It reads the `{ok, data, error, metadata}` envelope before treating a response as success. Transient rate responses get a backoff retry. `issue_token` is there when a browser needs a client-scoped subscription token.

## Check the business rule

The focused test proves the behavior that pays: chosen answer must be one of the declared options, then the service publishes it and reports live member count. No network needed for this check:

```bash
.venv/bin/python -m pytest -q
```

Reusable code lives in `src/poll_service.py`. One module on purpose. The example has one concept: turn a session answer into a visible realtime result.

## Going to production: Nonprofit Live Poll Python

Quick start is above. For a real deployment you'll also need the details below for Nonprofit Live Poll Python.

**Account & key**

**Nonprofit Live Poll Python:** Sign in once at the [Infrai console](https://infrai.cc) for a key. The same key and wallet span every capability, plain REST from any language over HTTP, no SDK. Top-ups, autorecharge and usage live in the docs: https://docs.infrai.cc.

**Nonprofit Live Poll Python: Realtime**
- **Nonprofit Live Poll Python:** Mint **short-lived client tokens server-side** (`POST /v1/realtime/token/issue`); never ship your project key to the browser.