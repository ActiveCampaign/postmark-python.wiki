# Trigger Inbound Rules

Inbound rule triggers allow you to block or filter inbound messages by sender address or domain. These are managed through `ServerClient`. You will need a server API token.

```python
import postmark

client = postmark.ServerClient("your-server-token")
```

## List Inbound Rules

```python
import asyncio

async def main():
    result = await client.inbound_rules.list()

    print(f"Total inbound rules: {result.total}")
    for rule in result.items:
        print(f"  [{rule.id}] {rule.rule}")

asyncio.run(main())
```

## Create an Inbound Rule

Block inbound messages from a specific address or domain.

```python
import asyncio

async def main():
    # Block a specific address
    rule = await client.inbound_rules.create("spam@example.com")
    print(f"Created rule: [{rule.id}] {rule.rule}")

    # Block an entire domain
    rule = await client.inbound_rules.create("@spammydomain.com")
    print(f"Created rule: [{rule.id}] {rule.rule}")

asyncio.run(main())
```

## Delete an Inbound Rule

```python
import asyncio

async def main():
    result = await client.inbound_rules.delete(trigger_id=1234)
    print(result.message)

asyncio.run(main())
```

## Further Reading

- [Messages](Messages) — Bypass or retry blocked inbound messages
- [Error Handling](Error-Handling)
- [Postmark Inbound Rules API](https://postmarkapp.com/developer/api/inbound-rules-api)
