# Servers

Manage multiple servers across your account using `AccountClient`. You will need an account API token.

```python
import postmark

account = postmark.AccountClient("your-account-token")
```

## List Servers

```python
import asyncio

async def main():
    result = await account.server.list()

    print(f"Total servers: {result.total}")
    for server in result.items:
        print(f"  [{server.id}] {server.name}")
        print(f"       Color:         {server.color.value}")
        print(f"       Delivery type: {server.delivery_type.value}")
        print(f"       SMTP enabled:  {server.smtp_api_activated}")

asyncio.run(main())
```

## Get a Server

```python
async def main():
    server = await account.server.get(server_id=1234567)

    print(f"ID:               {server.id}")
    print(f"Name:             {server.name}")
    print(f"Color:            {server.color.value}")
    print(f"Delivery type:    {server.delivery_type.value}")
    print(f"SMTP enabled:     {server.smtp_api_activated}")
    print(f"Track opens:      {server.track_opens}")
    print(f"Track links:      {server.track_links.value}")
    print(f"Inbound address:  {server.inbound_address}")
    print(f"Spam threshold:   {server.inbound_spam_threshold}")
```

## Create a Server

```python
import asyncio
from postmark.models.servers import DeliveryType, ServerColor

async def main():
    server = await account.server.create(
        name="My New Server",
        color=ServerColor.BLUE,
        delivery_type=DeliveryType.SANDBOX,
        track_opens=True,
    )

    print(f"Created: [{server.id}] {server.name}")
    print(f"Inbound address: {server.inbound_address}")

asyncio.run(main())
```

`DeliveryType` values: `LIVE`, `SANDBOX`

## Edit a Server

```python
from postmark.models.servers import ServerColor

async def main():
    server = await account.server.edit(
        server_id=1234567,
        name="Renamed Server",
        color=ServerColor.RED,
    )
    print(f"Updated: {server.name}")
```

## Delete a Server

```python
async def main():
    result = await account.server.delete(server_id=1234567)
    print(result.message)
```

## Further Reading

- [Server](Server) — View and update the current server's settings via ServerClient
- [Error Handling](Error-Handling)
- [Postmark Servers API](https://postmarkapp.com/developer/api/servers-api)
