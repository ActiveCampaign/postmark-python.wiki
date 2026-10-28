# Sync Client

`postmark.sync` provides a synchronous wrapper around the async clients. It runs all API calls on a background event loop thread and blocks until each call completes — no `async/await` or `asyncio.run()` required.

## When to use it

| Situation | Recommended client |
|---|---|
| One-off scripts, CLI tools | `postmark.sync` |
| Flask, Django, or other sync web frameworks | `postmark.sync` |
| Jupyter notebooks | Either — see [Jupyter notebooks](#jupyter-notebooks) below |
| FastAPI, async workers, or high-throughput apps | `postmark.ServerClient` (async) |
| Sending many emails concurrently | `postmark.ServerClient` (async) |

## Quick Start

```python
import postmark

with postmark.sync.ServerClient("your-server-token") as client:
    response = client.outbound.send({
        "sender": "sender@example.com",
        "to": "recipient@example.com",
        "subject": "Hello from Postmark",
        "text_body": "Sent with postmark.sync — no async required.",
    })
    print(f"Message ID: {response.message_id}")
    print(f"Accepted:   {response.success}")
```

## Client Types

Both clients mirror their async counterparts and accept the same constructor parameters.

### SyncServerClient

Used for sending email and all server-level operations (bounces, templates, stats, webhooks, streams).

```python
import postmark

client = postmark.sync.ServerClient(
    server_token="your-server-token",
    retries=3,       # retries on rate limit, server errors, and timeouts
    timeout=5.0,     # request timeout in seconds
    base_url=None,   # override API base URL (e.g. for local mocks)
)
```

**Available managers:** `outbound`, `bounces`, `templates`, `inbound`, `inbound_rules`, `server`, `stream`, `stats`, `webhooks`, `suppressions`

### SyncAccountClient

Used for account-level operations (domains, sender signatures, servers, data removals).

```python
import postmark

client = postmark.sync.AccountClient(
    account_token="your-account-token",
    retries=3,
    timeout=30.0,
)
```

**Available managers:** `domain`, `signature`, `server`, `templates`, `data_removals`

## Context Manager

Use `with` to ensure the underlying HTTP connection pool is closed when the block exits:

```python
with postmark.sync.ServerClient(token) as client:
    response = client.outbound.send({...})
```

For long-lived processes, instantiate once and call `.close()` explicitly when shutting down:

```python
client = postmark.sync.ServerClient(token)

# ... use client ...

client.close()
```

## Streaming Methods

`stream()` methods (`outbound.stream()`, `bounces.stream()`, `outbound.stream_bulk_requests()`, etc.) return a complete **list** on the sync client — all pages are fetched upfront into memory.

```python
with postmark.sync.ServerClient(token) as client:
    # Fetches all pages, returns a list
    messages = client.outbound.stream(max_messages=500)
    for msg in messages:
        print(msg.subject)

    # Cap results to avoid fetching everything
    bounces = client.bounces.stream(max_bounces=100)

    # Bulk requests (cursor-paginated); use max_requests to cap them
    bulk = client.outbound.stream_bulk_requests(max_requests=100)
```

Use `max_messages` / `max_bounces` / `max_requests` to cap the result size. For lazy page-by-page iteration, use the async client with `async for`.

## Jupyter Notebooks

Jupyter already runs an event loop, so both the async and sync clients work in a notebook — but use them differently:

**Async (preferred in notebooks):** Use `await` directly in a cell — no `asyncio.run()`:

```python
async with postmark.ServerClient(token) as client:
    response = await client.outbound.send({...})
print(response.message_id)
```

**Sync:** Also works in notebooks since it runs on a separate background thread:

```python
import postmark

with postmark.sync.ServerClient(token) as client:
    response = client.outbound.send({...})
print(response.message_id)
```

> Do **not** use `asyncio.run()` in a Jupyter cell — it raises `RuntimeError: This event loop is already running`.

## Examples

- [`examples/sync/outbound_messages/send_sync_simple.py`](../blob/main/examples/sync/outbound_messages/send_sync_simple.py) — send a single email synchronously
- [`examples/sync/outbound_messages/send_sync_batch.py`](../blob/main/examples/sync/outbound_messages/send_sync_batch.py) — send a batch synchronously
- [`examples/sync/`](../tree/main/examples/sync) — full sync example library

## How It Works

`postmark.sync` starts a single daemon thread with a persistent event loop when first imported. Each sync method call submits a coroutine to that loop via `asyncio.run_coroutine_threadsafe()` and blocks the calling thread until it completes. The underlying `httpx.AsyncClient` stays alive between calls, so HTTP connections are pooled normally.

This means the sync client works correctly from any thread, including Jupyter's event loop thread, Flask request handlers, and threads spawned by your own code.
