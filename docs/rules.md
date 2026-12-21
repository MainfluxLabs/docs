# Rules

The Rules service provides a **rule engine** for condition matching on incoming device messages — by threshold comparison, by checking the message position against an area, or by running a Lua script and using its result.

The engine is driven by the event stream: every message published by a thing is evaluated against all rules assigned to that thing. Rules are created within a group and then assigned to individual things. Scripts are also created within a group, and referenced by ID from a rule's script conditions.

**Prerequisite:** the thing's profile must have `rule_enabled: true` set in its `config` (see [Dispatcher Flags](messaging.md#dispatcher-flags)) — otherwise its messages never reach the rules engine, and assigned rules simply never fire.

## Rules

A rule evaluates a set of conditions against an incoming payload. When conditions are met according to the configured operator (`AND` or `OR`), the rule triggers one or more actions.

| Field         | Description                                                                                                                                                      |
| ------------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `id`          | Unique rule identifier                                                                                                                                           |
| `group_id`    | ID of the group the rule belongs to                                                                                                                              |
| `name`        | Human-readable rule name                                                                                                                                         |
| `description` | Optional free-form description                                                                                                                                   |
| `input`       | What triggers evaluation — `type` (`message` or `alarm`), `thing_ids` (1–100 thing IDs, set on creation only), and an optional `config` (e.g. `subtopic` filter) |
| `conditions`  | List of conditions to evaluate — `threshold`, `script` or `geofence` (see below)                                                                                 |
| `operator`    | `AND` or `OR` — required when more than one condition is defined                                                                                                 |
| `actions`     | List of actions to trigger when the conditions are met (see below)                                                                                               |

Every thing in `thing_ids` must belong to the rule's group; otherwise rule creation fails with `403 Forbidden`.

### Conditions

Each condition has a required `type`, which selects how it's evaluated.

| Field        | Description                                                                                                                                                                            |
| ------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `type`       | `threshold`, `script` or `geofence`                                                                                                                                                    |
| `field`      | Threshold only. The payload field name to evaluate. For SenML messages, this matches the `name` key. For JSON messages, dot-notation paths are supported (e.g. `sensors.temperature`). |
| `comparator` | Threshold only. Comparison operator: `==`, `>=`, `<=`, `>`, `<`                                                                                                                        |
| `threshold`  | Threshold only. Numeric value to compare against                                                                                                                                       |
| `script_id`  | Script only. ID of the [script](#scripts) to run                                                                                                                                       |
| `mode`       | Geofence only. `inside`, `outside`, `enter` or `exit`                                                                                                                                  |
| `area`       | Geofence only. Polygon of 3 to 100 `{"lat", "lon"}` points (see [Geofence conditions](#geofence-conditions))                                                                           |

#### Script conditions

A `script` condition runs the referenced Lua script and uses its return value as the result: a strict `return true` counts as met, anything else — `return false`, no return, or a runtime error — counts as not met. The script's result is combined with any other conditions on the rule the same way a threshold result would be, under the rule's `operator`. Script conditions run with a **read-only** API (only `mfx.log` is available, since a condition must not have side effects), and are only supported on `message`-input rules, not `alarm`-input rules. The script's result, logs and runtime error are recorded in the [rule run](#rule-runs).

#### Geofence conditions

A `geofence` condition checks the position of each message record against the area. The position is read with the coordinate fields of the thing's profile (see [Coordinates](messaging.md#coordinates)). A position on an edge counts as inside, and a record without a position matches no mode.

| Mode      | Matches                                                                              |
| --------- | ------------------------------------------------------------------------------------ |
| `inside`  | Every record inside the area                                                         |
| `outside` | Every record outside the area                                                        |
| `enter`   | A record inside the area when the previous position of the thing is outside the area |
| `exit`    | A record outside the area when the previous position of the thing is inside the area |

For `enter` and `exit`, the service stores the last position per rule and thing, in the order the messages arrive. The records of one message are compared by time. The first position only sets the starting point and matches neither mode. The stored positions are removed when the conditions or the input of the rule change.

The last point of the area connects to the first. Edges must not cross or touch, except where neighbouring edges meet. A rule with a missing or invalid `mode` or `area` is rejected with `400 Bad Request`.

An area crossing the 180th meridian is not rejected, but covers the opposite side of the world. Split it into two conditions, joined with `OR` for `inside` and with `AND` for `outside`. Splitting does not work for `enter` and `exit`, because moving between the two areas counts as a crossing.

Geofence conditions are only supported on `message`-input rules, not `alarm`-input rules.

### Actions

Each action has a required `type`, which selects what happens when the rule triggers.

| Field   | Description                                                             |
| ------- | ----------------------------------------------------------------------- |
| `type`  | `alarm`, `smtp`, `smpp`, or `webhook`                                   |
| `id`    | `smtp`/`smpp` only. ID of the notifier to send the notification through |
| `level` | `alarm` only. Alarm severity, 1–5                                       |

A `webhook` action forwards the message to the webhooks registered for the thing that published it, so it takes no `id`. `alarm` actions are only supported on `message`-input rules — an `alarm`-input rule cannot raise another alarm.

### Create Rules

```bash
curl -s -S -i -X POST \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "rules": [
      {
        "name": "Temperature and Humidity Alert",
        "description": "Triggers when temperature exceeds 45°C and humidity drops below 20%",
        "input": {
          "type": "message",
          "thing_ids": ["123e4567-e89b-12d3-a456-426614174000"]
        },
        "conditions": [
          {"type": "threshold", "field": "temperature", "comparator": ">", "threshold": 45},
          {"type": "threshold", "field": "humidity", "comparator": "<", "threshold": 20}
        ],
        "operator": "AND",
        "actions": [
          {"type": "smtp", "id": "513e2557-e09b-42d3-a456-425614175403"},
          {"type": "alarm", "level": 3}
        ]
      }
    ]
  }' \
  http://localhost/svcrules/groups/<group_id>/rules
```

A rule with a script condition instead:

```bash
curl -s -S -i -X POST \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "rules": [
      {
        "name": "Condensation Risk Alert",
        "input": {
          "type": "message",
          "thing_ids": ["123e4567-e89b-12d3-a456-426614174000"]
        },
        "conditions": [
          {"type": "script", "script_id": "456e4567-e89b-12d3-a456-426614174abc"}
        ],
        "actions": [
          {"type": "alarm", "level": 3}
        ]
      }
    ]
  }' \
  http://localhost/svcrules/groups/<group_id>/rules
```

A rule with a geofence condition, which raises an alarm when the thing leaves the area:

```bash
curl -s -S -i -X POST \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "rules": [
      {
        "name": "Vehicle Left Depot",
        "input": {
          "type": "message",
          "thing_ids": ["123e4567-e89b-12d3-a456-426614174000"]
        },
        "conditions": [
          {
            "type": "geofence",
            "mode": "exit",
            "area": [
              {"lat": 45.25, "lon": 19.82},
              {"lat": 45.27, "lon": 19.82},
              {"lat": 45.27, "lon": 19.85}
            ]
          }
        ],
        "actions": [
          {"type": "alarm", "level": 3}
        ]
      }
    ]
  }' \
  http://localhost/svcrules/groups/<group_id>/rules
```

### List Rules by Group

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/svcrules/groups/<group_id>/rules?offset=0&limit=20"
```

Both rule list endpoints support `offset`, `limit` (max 200), `order` (`id` or `name`), `dir` (`asc`/`desc`), `name` (partial match), and `input_type` (`message`/`alarm`) query parameters.

### List Rules by Thing

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  "http://localhost/svcrules/things/<thing_id>/rules"
```

### View a Rule

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  http://localhost/rules/<rule_id>
```

### Update a Rule

```bash
curl -s -S -i -X PUT \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "name": "Temperature Alert",
    "input": {"type": "message"},
    "conditions": [{"type": "threshold", "field": "temperature", "comparator": ">", "threshold": 50}],
    "actions": [{"type": "alarm", "level": 3}]
  }' \
  http://localhost/rules/<rule_id>
```

Updating a rule does not affect its thing assignments, and its `input` takes no `thing_ids` — use the assign/unassign endpoints below for that.

### Assign Things to a Rule

```bash
curl -s -S -i -X POST \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{"thing_ids": ["123e4567-e89b-12d3-a456-426614174000"]}' \
  http://localhost/rules/<rule_id>/things
```

### Unassign Things from a Rule

```bash
curl -s -S -i -X PATCH \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{"thing_ids": ["123e4567-e89b-12d3-a456-426614174000"]}' \
  http://localhost/rules/<rule_id>/things
```

### List Things Assigned to a Rule

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  http://localhost/rules/<rule_id>/things
```

### Delete Rules

```bash
curl -s -S -i -X PATCH \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{"rule_ids": ["789e4567-e89b-12d3-a456-426614174abc"]}' \
  http://localhost/rules
```

## Scripts

A Lua script is a group-scoped resource, referenced by ID from a rule's [script conditions](#script-conditions) — it is not assigned to things directly, and only runs when a rule's condition invokes it.

| Field         | Description                           |
| ------------- | ------------------------------------- |
| `id`          | Unique script identifier              |
| `group_id`    | ID of the group the script belongs to |
| `name`        | Human-readable script name            |
| `description` | Optional free-form description        |
| `script`      | Lua source code (max 65,535 bytes)    |

### Execution Environment

Each script execution receives an isolated Lua environment with an `mfx` global:

| Field / Function       | Description                                                        |
| ---------------------- | ------------------------------------------------------------------ |
| `mfx.message.payload`  | Parsed message payload (JSON object or array item)                 |
| `mfx.message.subtopic` | Message subtopic                                                   |
| `mfx.message.created`  | Message creation timestamp (Unix time in nanoseconds)              |
| `mfx.message.thing_id` | ID of the thing that published the message                         |
| `mfx.log(message)`     | Appends a message to the run log (max 256 lines, 2048 chars each). |

`mfx.log` is currently the only bound function, since scripts only run as read-only rule conditions today. Available Lua standard libraries: `base`, `math`, `string`, `table`. The `print`, `dofile`, `loadfile` and `load` functions are disabled. Scripts are capped at 1,000,000 instructions and 65,535 bytes of source.

Example condition script — flags condensation risk from a payload's `temperature` and `humidity` fields:

```lua
local payload = mfx.message.payload
local temp = tonumber(payload["temperature"])
local hum  = tonumber(payload["humidity"])

if not temp or not hum or hum <= 0 then
  mfx.log("Invalid or missing fields")
  return
end

-- Magnus formula: dew point from temperature and relative humidity
local gamma = math.log(hum / 100.0) + (17.625 * temp) / (243.04 + temp)
local dew_point = 243.04 * gamma / (17.625 - gamma)
local spread = temp - dew_point  -- smaller spread → closer to condensation

mfx.log(string.format("temp=%.1f  hum=%.1f%%  dew_point=%.1f  spread=%.1f",
  temp, hum, dew_point, spread))

-- condensation risk if the surface is within 2°C of the dew point
return spread <= 2.0
```

### Create Scripts

```bash
curl -s -S -i -X POST \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{
    "scripts": [
      {
        "name": "Condensation risk",
        "description": "Flags condensation risk from temperature and humidity readings",
        "script": "local payload = mfx.message.payload\n..."
      }
    ]
  }' \
  http://localhost/svcrules/groups/<group_id>/scripts
```

### List Scripts by Group

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  http://localhost/svcrules/groups/<group_id>/scripts
```

The script list supports `offset`, `limit` (max 200), `order` (`id` or `name`), `dir` (`asc`/`desc`), and `name` (partial match) query parameters.

### View a Script

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  http://localhost/svcrules/scripts/<script_id>
```

### Update a Script

```bash
curl -s -S -i -X PUT \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{"name": "Condensation risk (v2)", "script": "..."}' \
  http://localhost/svcrules/scripts/<script_id>
```

### Delete Scripts

```bash
curl -s -S -i -X PATCH \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{"script_ids": ["456e4567-e89b-12d3-a456-426614174abc"]}' \
  http://localhost/svcrules/scripts
```

## Rule Runs

A rule run is stored when a rule fires, or when its evaluation, a condition or an action fails. It records the result of each evaluated condition and executed action.

| Field         | Description                                                                        |
| ------------- | ---------------------------------------------------------------------------------- |
| `id`          | Unique run identifier                                                              |
| `rule_id`     | ID of the rule                                                                     |
| `thing_id`    | ID of the thing whose message or alarm the rule evaluated                          |
| `started_at`  | Run start timestamp (RFC 3339)                                                     |
| `finished_at` | Run end timestamp (RFC 3339)                                                       |
| `status`      | `fail` when the evaluation, a condition or an action fails, else `success`         |
| `error`       | Evaluation error that belongs to no single condition or action, if any             |
| `conditions`  | Evaluated conditions with `type`, `script_id`, `met`, `result`, `logs` and `error` |
| `actions`     | Executed actions with `type`, `id` and `error`                                     |

### List Runs for a Rule

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  http://localhost/rules/<rule_id>/runs
```

### List Runs for a Thing

```bash
curl -s -S -i \
  -H "Authorization: Bearer <user_token>" \
  http://localhost/svcrules/things/<thing_id>/runs
```

Both listing endpoints support `status` (`success`/`fail`), `from` and `to` (Unix time in milliseconds), `offset`, `limit` (max 200), `order` (`id`, `started_at`, `finished_at` or `status`) and `dir` query parameters.

### Delete Runs

```bash
curl -s -S -i -X PATCH \
  -H "Authorization: Bearer <user_token>" \
  -H "Content-Type: application/json" \
  -d '{"run_ids": ["789e4567-e89b-12d3-a456-426614174def"]}' \
  http://localhost/svcrules/runs
```

For the full API reference, see the [API documentation](https://mainfluxlabs.github.io/docs/swagger/).
