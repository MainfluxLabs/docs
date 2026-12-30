# Storage

Mainflux uses TimescaleDB as its primary message store. PostgreSQL is available as an optional add-on.

## Writers

Writers consume Mainflux messages, transform them to the desired format, and store them in the database.

For proper consumption of messages based on subtopics and their transformation, see [Subtopics](messaging.md#subtopics) and [Configure Profile Config](messaging.md#configure-profile-config) sections on the messaging page.

TimescaleDB, the TimescaleDB Writer and the TimescaleDB Reader are part of the core composition and start automatically with the platform.

PostgreSQL Writer and PostgreSQL Reader are optional add-ons:

```bash
docker-compose -f docker/docker-compose.yml -f docker/addons/postgres-writer/docker-compose.yml -f docker/addons/postgres-reader/docker-compose.yml up -d
```

## Readers

Readers expose an HTTP API for querying messages persisted by writers. Message queries accept either a user token or a Thing key:

```
Authorization: Bearer <user_token>
Authorization: Thing <thing_key>
```

### Endpoints

Each reader exposes the same API for both SenML and JSON formats:

| Method   | Path                               | Description                                |
| -------- | ---------------------------------- | ------------------------------------------ |
| `GET`    | `/senml`                           | List SenML messages                        |
| `POST`   | `/senml/search`                    | Search SenML messages (request body)       |
| `GET`    | `/senml/export`                    | Export SenML messages                      |
| `DELETE` | `/senml`                           | Delete all SenML messages (admin)          |
| `DELETE` | `/senml/{thingId}`                 | Delete SenML messages for a specific thing |
| `GET`    | `/json`                            | List JSON messages                         |
| `POST`   | `/json/search`                     | Search JSON messages (request body)        |
| `GET`    | `/json/export`                     | Export JSON messages                       |
| `DELETE` | `/json`                            | Delete all JSON messages (admin)           |
| `DELETE` | `/json/{thingId}`                  | Delete JSON messages for a specific thing  |
| `GET`    | `/groups/{groupId}/messages/stats` | Count messages of group things             |
| `GET`    | `/orgs/{orgId}/messages/stats`     | Count messages of organization things      |
| `GET`    | `/backup`                          | Export full message backup (admin)         |
| `POST`   | `/restore`                         | Restore messages from backup (admin)       |

### Query parameters

| Parameter  | Description                                                                           | Default |
| ---------- | ------------------------------------------------------------------------------------- | ------- |
| `offset`   | Number of messages to skip                                                            | 0       |
| `limit`    | Maximum number of messages to return (max 1000)                                       | 10      |
| `subtopic` | Filter by subtopic                                                                    |         |
| `thing_id` | Filter by thing ID                                                                    |         |
| `protocol` | Filter by protocol                                                                    |         |
| `from`     | Start of time range (nanoseconds)                                                     |         |
| `to`       | End of time range (nanoseconds)                                                       |         |
| `area`     | Filter by position, repeated once per polygon point (see [Area filter](#area-filter)) |         |
| `dir`      | Sort direction                                                                        | `desc`  |

SenML-only parameters: `name`, `v`, `vb`, `vs`, `vd`, `comparator` (`eq`, `lt`, `le`, `gt`, `ge`).

JSON-only parameters: `key_val` (repeatable `key:value`, `key` or `:value` pair that every returned message matches; the first colon separates the key from the value, so a value without a key starts with a colon and matches the value in any payload field; the key is dot-separated), `comparator` (`eq`, `starts_with`, `contains`).

Example: `GET /json?key_val=temperature:20&key_val=humidity&key_val=:online` returns messages whose `temperature` equals `20`, whose `humidity` is not null and that hold `online` in any payload field.

Export-only parameters:

| Parameter     | Description                         | Values        | Default             |
| ------------- | ----------------------------------- | ------------- | ------------------- |
| `convert`     | Output format                       | `json`, `csv` | `json`              |
| `time_format` | Timestamp format in exported output | `rfc3339`     | nanoseconds (int64) |

### Area filter

Messages stored with a position (see [Coordinates](messaging.md#coordinates)) have `lat` and `lon` fields. The area filter returns only messages whose position is inside a polygon or on its edge. Messages without a position are excluded.

The polygon is given by the `area` query parameter, written as `lat,lon` and repeated once per point, in order. The last point connects to the first:

```bash
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/json?area=45.25,19.82&area=45.27,19.82&area=45.27,19.85"
```

In a search request, `area` is a list of points in the request body:

```json
"area": [
  {"lat": 45.25, "lon": 19.82},
  {"lat": 45.27, "lon": 19.82},
  {"lat": 45.27, "lon": 19.85}
]
```

An area has 3 to 100 points, with latitude from -90 to 90 and longitude from -180 to 180. Edges must not cross or touch, except where neighbouring edges meet. A request with an invalid area fails with `400 Bad Request`.

An area crossing the 180th meridian is not rejected, but covers the opposite side of the world. Split it into two areas and send one request for each.

The filter applies to list, search, export, aggregation and delete, for both SenML and JSON. Only the `first` and `last` aggregations return `lat` and `lon`. A delete request with `area` deletes only the messages inside the area.

The newest position of a thing is the newest message inside an area that covers the whole world. Use `/senml` for SenML messages:

```bash
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/json?thing_id=<thing_id>&limit=1&area=-90,-180&area=-90,180&area=90,180&area=90,-180"
```

### Aggregation

Time-based aggregation groups messages into time buckets and computes an aggregate value per bucket. Both `agg_type` and `agg_interval` must be provided together.

| Parameter      | Description                                        | Values                                                                                   |
| -------------- | -------------------------------------------------- | ---------------------------------------------------------------------------------------- |
| `agg_type`     | Aggregation function                               | `min`, `max`, `avg`, `count`, `first`, `last`                                            |
| `agg_interval` | Time bucket unit                                   | `microsecond`, `millisecond`, `second`, `minute`, `hour`, `day`, `week`, `month`, `year` |
| `agg_value`    | Number of interval units per bucket (default: `1`) | See per-interval limits below                                                            |
| `agg_field`    | Payload field(s) to aggregate (JSON only)          | dot-notation, comma-separated                                                            |

`agg_value` maximum per interval:

| Interval      | Max  |
| ------------- | ---- |
| `microsecond` | 1000 |
| `millisecond` | 1000 |
| `second`      | 60   |
| `minute`      | 60   |
| `hour`        | 24   |
| `day`         | 31   |
| `week`        | 52   |
| `month`       | 12   |
| `year`        | 10   |

Buckets of intervals up to `week` are aligned to the Unix epoch in UTC. Weeks start on Monday at 00:00 UTC.

### List messages

```bash
curl -s -S -X GET \
  -H "Authorization: Thing <thing_key>" \
  "http://localhost/reader/senml?limit=5&offset=0"
```

**Response**

```json
{
  "total": 100,
  "offset": 0,
  "limit": 5,
  "messages": [
    {
      "thing_id": "513d02d2-16c1-4f23-98be-9e12f8fee898",
      "protocol": "mqtt",
      "name": "voltage",
      "unit": "V",
      "value": 120.1,
      "time": 1715000000000000000
    }
  ]
}
```

### List messages for a specific thing

```bash
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/senml?thing_id=<thing_id>&limit=5"
```

### List messages with time range

```bash
curl -s -S -X GET \
  -H "Authorization: Thing <thing_key>" \
  "http://localhost/reader/senml?from=1715000000000000000&to=1715003600000000000&limit=100"
```

### List messages with aggregation

Average voltage per hour over the last day:

```bash
curl -s -S -X GET \
  -H "Authorization: Thing <thing_key>" \
  "http://localhost/reader/senml?agg_type=avg&agg_interval=hour&agg_value=1&from=1715000000000000000"
```

**Response**

```json
{
  "total": 24,
  "offset": 0,
  "limit": 10,
  "messages": [
    {
      "thing_id": "513d02d2-16c1-4f23-98be-9e12f8fee898",
      "protocol": "mqtt",
      "name": "",
      "unit": "",
      "value": 119.8,
      "time": 1715000000000000000
    }
  ]
}
```

Max temperature per 5-second bucket from a JSON payload:

```bash
curl -s -S -X GET \
  -H "Authorization: Thing <thing_key>" \
  "http://localhost/reader/json?agg_type=max&agg_interval=second&agg_value=5&agg_field=temperature"
```

### Search messages

Search accepts the same filters as query parameters but via a JSON request body, supporting multiple concurrent queries:

```bash
curl -s -S -X POST \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '[
    {
      "thing_id": "513d02d2-16c1-4f23-98be-9e12f8fee898",
      "name": "voltage",
      "from": 1715000000000000000,
      "limit": 100
    }
  ]' \
  "http://localhost/reader/senml/search"
```

### Export messages

Export returns all matching messages without pagination. Append `convert=csv` to download as CSV. Both formats include `lat` and `lon`, which are empty in CSV and omitted in JSON for messages without a position:

```bash
# JSON format
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/senml/export?thing_id=<thing_id>" \
  -o messages.json

# CSV format
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/senml/export?thing_id=<thing_id>&convert=csv" \
  -o messages.csv
```

### Message stats

Message stats count the SenML and JSON messages of the things in a group or an organization per time bucket, protocol and thing. Stats require a user token:

- group stats require viewer access to the group;
- organization stats count the things in the organization groups the user can view.

| Parameter      | Description                                    | Required |
| -------------- | ---------------------------------------------- | -------- |
| `from`         | Start of time range (nanoseconds, inclusive)   | yes      |
| `to`           | End of time range (nanoseconds, exclusive)     | yes      |
| `agg_interval` | Bucket unit, same values as in aggregation     | yes      |
| `agg_value`    | Number of interval units per bucket            | no       |

`to` must be after `from`, and `agg_value` follows the aggregation limits. Buckets are aligned as in [aggregation](#aggregation). A range holds at most 1000 buckets of an interval up to `week`.

Only messages within the range are counted. `senml` counts SenML records and `json` counts JSON messages. Only buckets, protocols and things with at least one message are listed.

```bash
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/groups/<group_id>/messages/stats?from=1715000000000000000&to=1715086400000000000&agg_interval=hour"
```

```bash
curl -s -S -X GET \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/orgs/<org_id>/messages/stats?from=1715000000000000000&to=1715086400000000000&agg_interval=hour"
```

**Response**

```json
{
  "from": 1715000000000000000,
  "to": 1715086400000000000,
  "agg_interval": "hour",
  "agg_value": 1,
  "counts": [
    {
      "time": 1714996800000000000,
      "protocol": "mqtt",
      "thing_id": "513d02d2-16c1-4f23-98be-9e12f8fee898",
      "senml": 12,
      "json": 0
    },
    {
      "time": 1715000400000000000,
      "protocol": "http",
      "thing_id": "513d02d2-16c1-4f23-98be-9e12f8fee898",
      "senml": 0,
      "json": 3
    }
  ]
}
```

### Delete messages

Delete messages for a specific thing (requires user token):

```bash
curl -s -S -X DELETE \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/senml/<thing_id>"
```

Delete all messages (requires admin token):

```bash
curl -s -S -X DELETE \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/reader/senml"
```

### Backup and restore

Backup exports the full message store as JSON (requires admin token):

```bash
curl -s -S -X GET \
  -H "Authorization: Bearer <admin_token>" \
  "http://localhost/reader/backup" \
  -o backup.json
```

Restore loads messages from a previously exported backup:

```bash
curl -s -S -X POST \
  -H "Authorization: Bearer <admin_token>" \
  -H "Content-Type: application/json" \
  -d @backup.json \
  "http://localhost/reader/restore"
```

For the full API reference, see the [API documentation](https://mainfluxlabs.github.io/docs/swagger/).
