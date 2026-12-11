# Commands

Commands service stores every command sent to a thing or a group, so users can see what was sent, to which thing or group, and by whom. It consumes the thing and group command subjects from the message broker and serves the stored commands over HTTP.

| Field              | Description                                                                         |
| ------------------ | ----------------------------------------------------------------------------------- |
| `id`               | Command ID (UUID), assigned when the command is stored                              |
| `sender_type`      | `user`, `thing` or `system` (a platform service) — who sent the command             |
| `sender_id`        | ID of the sending user or thing; omitted for `system` commands                      |
| `subtopic`         | Command subtopic; omitted when empty                                                |
| `protocol`         | Protocol or service the command was sent with (`http`, `mqtt`, `certs`, `shadows`…) |
| `payload`          | Command payload (see [Payload](#payload)); omitted when empty                       |
| `payload_encoding` | How `payload` is encoded: `json`, `text` or `base64`                                |
| `created`          | Unix time in nanoseconds when the command was sent                                  |
| `status`           | `sent`                                                                              |

## How it works

- Every command published to `things.<id>.commands` or `groups.<id>.commands` (with any subtopic) is stored, whichever adapter or service sent it.
- A command sent to a group is stored once, with the group as its recipient, not once per thing of the group.
- The sender is a `user` for commands sent with a user token, a `thing` for commands sent with a thing key, and `system` for commands sent by a platform service, such as certs or shadows.
- Commands sent by the certs service are stored without their payload.
- OTA updates use their own subjects and are tracked by the [OTA](ota.md) service.

Authorization is delegated to the Things service: listing commands requires `viewer` access on the thing's or the group's group.

## Payload

The payload is returned in a form JSON carries without changing it, and `payload_encoding` tells which one:

| `payload_encoding` | `payload`                                                   |
| ------------------ | ----------------------------------------------------------- |
| `json`             | JSON payload, returned as JSON                              |
| `text`             | Other UTF-8 payload, returned as a string                   |
| `base64`           | Any other payload, such as raw device bytes, base64-encoded |

## Listing commands

```bash
# List commands sent to a thing
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  "https://localhost/svccommands/things/<thing_id>/commands?limit=10"

# List commands sent to a group
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  "https://localhost/svccommands/groups/<group_id>/commands?sender_type=user"
```

```json
{
  "total": 1,
  "offset": 0,
  "limit": 10,
  "dir": "desc",
  "commands": [
    {
      "id": "3f1c2a4e-8b7d-4f6a-9c0e-1d2b3a4c5d6e",
      "sender_type": "user",
      "sender_id": "7384fb1c-d0ae-4cbe-be52-c54223150fe3",
      "subtopic": "engine",
      "protocol": "http",
      "payload": { "command": "reboot" },
      "payload_encoding": "json",
      "created": 1793096198368527190,
      "status": "sent"
    }
  ]
}
```

Commands are listed newest first. Both endpoints accept the following query parameters:

| Parameter     | Description                                            |
| ------------- | ------------------------------------------------------ |
| `offset`      | Number of commands to skip (default `0`)               |
| `limit`       | Number of commands to return (default `10`, max `200`) |
| `dir`         | Order by sending time: `desc` (default) or `asc`       |
| `protocol`    | Filter by protocol                                     |
| `subtopic`    | Filter by subtopic                                     |
| `sender_type` | Filter by sender type: `user`, `thing` or `system`     |
| `sender_id`   | Filter by the sending user or thing                    |
| `from`        | Start time in nanoseconds (inclusive)                  |
| `to`          | End time in nanoseconds (exclusive)                    |

For the full API reference, see the [API documentation](https://mainfluxlabs.github.io/docs/swagger/).
