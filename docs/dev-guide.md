# Developer's guide

## Getting Mainflux

Mainflux source can be found in the official [Mainflux GitHub repository](https://github.com/MainfluxLabs/mainflux). You should fork this repository in order to make changes to the project. The forked version of the repository should be cloned using the following:

```bash
git clone <forked repository> $SOMEPATH/mainflux
cd $SOMEPATH/mainflux
```

**Note:** If your `$SOMEPATH` is equal to `$GOPATH/src/github.com/MainfluxLabs/mainflux`, make sure that your `$GOROOT` and `$GOPATH` do not overlap (otherwise, go modules won't work).

## Building

### Prerequisites

Make sure that you have [Protocol Buffers](https://developers.google.com/protocol-buffers/) (version 3.19.1) compiler (`protoc`) installed.

[Go Protobuf](https://github.com/golang/protobuf) installation instructions are [here](https://github.com/golang/protobuf#installation).
Go Protobuf uses C bindings, so you will need to install [C++ protobuf](https://github.com/google/protobuf) as a prerequisite.
Mainflux uses `Protocol Buffers for Go with Gadgets` to generate faster marshaling and unmarshaling Go code. Protocol Buffers for Go with Gadgets installation instructions can be found [here](https://github.com/gogo/protobuf).

[Go](https://golang.org/doc/install) is also required, in the version declared in [go.mod](https://github.com/MainfluxLabs/mainflux/blob/master/go.mod).

### Build All Services

Use the _GNU Make_ tool to build all Mainflux services:

```bash
make
```

Build artifacts will be put in the `build` directory.

> N.B. All Mainflux services are built as statically linked binaries. This makes them portable (they can be transferred to any platform and run there) because they contain all required libraries and do not rely on shared system libraries. This allows building [FROM scratch](https://hub.docker.com/_/scratch/) Docker images.

### Build Individual Microservice

Individual microservices can be built with:

```bash
make <microservice_name>
```

For example:

```bash
make http
```

will build the HTTP Adapter microservice.

### Building Dockers

Dockers can be built with:

```bash
make dockers
```

or individually with:

```bash
make docker_<microservice_name>
```

For example:

```bash
make docker_http
```

> N.B. Mainflux creates `FROM scratch` docker containers which are compact and small in size.

> N.B. The `things-db` and `users-db` containers are built from a vanilla PostgreSQL docker image downloaded from docker hub which does not persist the data when these containers are rebuilt. Thus, **rebuilding of all docker containers with `make dockers` or rebuilding the `things-db` and `users-db` containers separately with `make docker_things-db` and `make docker_users-db` respectively, will cause data loss. All your users, things, profiles, groups will be lost!** As we use this setup only for development, we don't guarantee any permanent data persistence. Though, in order to enable data retention, we have configured persistent volumes for each container that stores some data. If you want to update your Mainflux dockerized installation and want to keep your data, use `make cleandocker` to clean the containers and images and keep the data (stored in docker persistent volumes) and then `make run` to update the images and the containers. Check the [Cleaning up your dockerized Mainflux setup](#cleaning-up-your-dockerized-mainflux-setup) section for details. Please note that this kind of updating might not work if there are database changes.

#### Building Docker images for development

In order to speed up build process, you can use commands such as:

```bash
make dockers_dev
```

or individually with

```bash
make docker_dev_<microservice_name>
```

Commands `make dockers` and `make dockers_dev` are similar. The main difference is that building images in the development mode is done on the local machine, rather than an intermediate image, which makes building images much faster. Before running this command, corresponding binary needs to be built in order to make changes visible. This can be done using `make` or `make <service_name>` command. Commands `make dockers_dev` and `make docker_dev_<service_name>` should be used only for development to speed up the process of image building. **For deployment images, commands from section above should be used.**

### Suggested workflow

When the project is first cloned to your system, you will need to make sure and build all of the Mainflux services.

```bash
make
make dockers_dev
```

As you develop and test changes, only the services related to your changes will need to be rebuilt. This will reduce compile time and create a much more enjoyable development experience.

```bash
make <microservice_name>
make docker_dev_<microservice_name>
make run
```

### Overriding the default docker-compose configuration

Sometimes, depending on the use case and the user's needs it might be useful to override or add some extra parameters to the docker-compose configuration. These configuration changes can be done by specifying multiple compose files with the [docker-compose command line option -f](https://docs.docker.com/compose/reference/overview/) as described [here](https://docs.docker.com/compose/extends/).
The following format of the `docker-compose` command can be used to extend or override the configuration:

```
docker-compose -f docker/docker-compose.yml -f docker/docker-compose.custom1.yml -f docker/docker-compose.custom2.yml up [-d]
```

In the command above each successive file overrides the previous parameters.

A practical example in our case would be to enable debugging and tracing in NATS so that we can see better how are the messages moving around.

`docker-compose.nats-debugging.yml`

```yaml
version: "3"

services:
  nats:
    command: --debug -DV
```

When we have the override files in place, to compose the whole infrastructure including the persistent volumes we can execute:

```
docker-compose -f docker/docker-compose.yml -f docker/docker-compose.nats-debugging.yml up -d
```

**Note:** Please store your customizations to some folder outside the Mainflux's source folder and maybe add them to some other git repository. You can always apply your customizations by pointing to the right file using `docker-compose -f ...`.

### Cleaning up your dockerized Mainflux setup

If you want to clean your whole dockerized Mainflux installation you can use the `make pv=true cleandocker` command. Please note that **by default the `make cleandocker` command will stop and delete all of the containers and images, but NOT DELETE persistent volumes**. If you want to delete the gathered data in the system (the persistent volumes) please use the following command `make pv=true cleandocker` (pv = persistent volumes). This form of the command will stop and delete the containers, the images and will also delete the persistent volumes.

### Protobuf

If you've made any changes to `.proto` files, you should call `protoc` command prior to compiling individual microservices.

To do this by hand, execute:

```
protoc --gofast_out=plugins=grpc:. *.proto
protoc --gogo_out=plugins=grpc:. broker/*.proto
```

A shorthand to do this via `make` tool is:

```
make proto
```

> N.B. This must be done once at the beginning in order to generate protobuf Go structures needed for the build. However, if you don't change any of `.proto` files, this step is not mandatory, since all generated files are included in the repository (those are files with `.pb.go` extension).

### Cross-compiling for ARM

Mainflux can be compiled for ARM platform and run on Raspberry Pi or other similar IoT gateways, by following the instructions [here](https://dave.cheney.net/2015/08/22/cross-compilation-with-go-1-5) or [here](https://www.alexruf.net/golang/arm/raspberrypi/2016/01/16/cross-compile-with-go-1-5-for-raspberry-pi.html) as well as information
found [here](https://github.com/golang/go/wiki/GoArm). The environment variables `GOARCH=arm` and `GOARM=7` must be set for the compilation.

Cross-compilation for ARM with Mainflux make:

```
GOOS=linux GOARCH=arm GOARM=7 make
```

## Running tests

To run all of the tests you can execute:

```
make test
```

Dockertest is used for the tests, so to run them, you will need the Docker daemon/service running.

## Installing

Installing Go binaries is simple: just move them from `build` to `$GOBIN` (do not forget to add `$GOBIN` to your `$PATH`).

You can execute:

```
make install
```

which will do this copying of the binaries.

## Deployment

### Prerequisites

Mainflux depends on several infrastructural services, notably [NATS](https://www.nats.io/) broker and [PostgreSQL](https://www.postgresql.org/) database.

#### NATS

Mainflux uses NATS as its central message bus. For development purposes (when not run via Docker), it expects that NATS is installed on the local system.

To do this execute:

```
go install github.com/nats-io/nats-server/v2@latest
```

This installs the `nats-server` binary, which can be run with:

```
nats-server -js
```

#### PostgreSQL

Mainflux uses PostgreSQL to store metadata (`users`,`orgs`,`groups`,`things` and `profiles` entities alongside with authorization tokens).
It expects that PostgreSQL DB is installed, set up and running on the local system.

Information how to set-up (prepare) PostgreSQL database can be found [here](https://support.rackspace.com/how-to/postgresql-creating-and-dropping-roles/),
and it is done by executing following commands:

```
# Create `users` and `things` databases
sudo -u postgres createdb users
sudo -u postgres createdb things

# Set-up Postgres roles
sudo su - postgres
psql -U postgres
postgres=# CREATE ROLE mainflux WITH LOGIN ENCRYPTED PASSWORD 'mainflux';
postgres=# ALTER USER mainflux WITH LOGIN ENCRYPTED PASSWORD 'mainflux';
```

### Mainflux Services

Running the Mainflux microservices can be tricky, as there are many of them and each one requires configuration through environment variables.

The whole system (set of microservices) can be run with one command:

```
make rundev
```

which will properly configure and run all microservices.

> N.B. `make rundev` actually calls helper script `scripts/run.sh`, so you can inspect this script for the details.

## Events

Mainflux uses [Redis Streams](https://redis.io/topics/streams-intro) as an event log for event sourcing.
Each service publishes its events to its own stream:

- `things` to `mainflux.things`,
- `auth` to `mainflux.auth`,
- `users` to `mainflux.users`,
- `certs` to `mainflux.certs`,
- `webhooks` to `mainflux.webhooks`,
- `smtp-notifier` to `mainflux.smtp-notifier` and `smpp-notifier` to `mainflux.smpp-notifier`,
- `downlinks` to `mainflux.downlinks`,
- `modbus` to `mainflux.modbus`,
- `rules` to `mainflux.rules`,
- `alarms` to `mainflux.alarms`,
- `shadows` to `mainflux.shadows`,
- `filestore` to `mainflux.filestore`,
- `ota` to `mainflux.ota`.

Besides the operation-specific fields described below, every event carries the following fields:

- `operation` - the operation that produced the event,
- `occurred_at` - the time of the operation in RFC 3339 format,
- `evt_org_id` and `evt_group_id` - the org and the group to which the event belongs, empty when not applicable,
- `jwt_identity_user_id` and `jwt_identity_user_email` - the user who performed the operation, present only for user-initiated operations,
- `jwt_identity_impersonator_id` and `jwt_identity_impersonator_email` - the platform owner or admin who [impersonated](api.md#impersonate-user) that user, present only for operations performed in an impersonated session.

Events never carry secrets such as keys, passwords or tokens.

### Things Service

For every operation that has side effects (that is changing service state) `things`
service will generate new event and publish it to Redis Stream called `mainflux.things`.
Every event has its own event ID that is automatically generated and `operation`
field that can have one of the following values:

- `thing.create` for thing creation,
- `thing.update` for thing update,
- `thing.update_group_and_profile` for thing group and profile reassignment,
- `thing.update_metadata` for merging keys into thing metadata,
- `thing.update_external_key` for setting a thing external key (the key itself is not included),
- `thing.remove_external_key` for thing external key removal,
- `thing.remove` for thing removal,
- `profile.create` for profile creation,
- `profile.update` for profile update,
- `profile.remove` for profile removal,
- `group.create` for group creation,
- `group.update` for group update,
- `group.remove` for group removal,
- `group_membership.create` for adding a member to a group,
- `group_membership.update` for changing a group member's role,
- `group_membership.remove` for removing a member from a group.

By fetching and processing these events you can reconstruct `things` service state.
If you store some of your custom data in `metadata` field, this is the perfect
way to fetch it and process it. If you want to integrate through
[docker-compose.yml](https://github.com/MainfluxLabs/mainflux/blob/master/docker/docker-compose.yml)
you can use the `mainfluxlabs-es-redis` container. Connect to it and consume events
from the Redis Stream named `mainflux.things`.

#### Thing create event

Whenever thing is created, `things` service will generate new `create` event. This
event will have the following format:

```
1) "1555334740911-0"
2)  1) "id"
    2) "1c36273a-94ea-4802-84d6-a51de140112a"
    3) "group_id"
    4) "2c36273a-94ea-4802-84d6-a51de140112b"
    5) "profile_id"
    6) "3c36273a-94ea-4802-84d6-a51de140112c"
    7) "operation"
    8) "thing.create"
    9) "name"
    10) "d0"
    11) "metadata"
    12) "{}"
```

As you can see from this example, every odd field represents field name while every
even field represents field value. This is standard event format for Redis Streams.
If you want to extract `metadata` field from this event, you'll have to read it as
string first and then you can deserialize it to some structured format.

#### Thing update event

Whenever thing instance is updated, `things` service will generate new `update` event.
This event will have the following format:

```
1) "1555336161544-0"
2) 1) "id"
   2) "3c36273a-94ea-4802-84d6-a51de140112e"
   3) "profile_id"
   4) "3c36273a-94ea-4802-84d6-a51de140112c"
   5) "operation"
   6) "thing.update"
   7) "name"
   8) "weio"

```

Note that thing update event will contain only those fields that were updated using
update endpoint.

#### Thing remove event

Whenever thing instance is removed from the system, `things` service will generate and
publish new `remove` event. This event will have the following format:

```
1) 1) "1555339313003-0"
2) 1) "id"
   2) "3c36273a-94ea-4802-84d6-a51de140112e"
   3) "operation"
   4) "thing.remove"
```

#### Profile create event

Whenever profile instance is created, `things` service will generate and publish new
`create` event. This event will have the following format:

```
1) "1555334740918-0"
2) 1) "id"
   2) "16fb2748-8d3b-4783-b272-bb5f4ad4d661"
   3) "group_id"
   4) "2c36273a-94ea-4802-84d6-a51de140112b"
   5) "operation"
   6) "profile.create"
   7) "name"
   8) "p1"
```

#### Profile update event

Whenever profile instance is updated, `things` service will generate and publish new
`update` event. This event will have the following format:

```
1) "1555338870341-0"
2) 1) "id"
   2) "d9d8f31b-f8d4-49c5-b943-6db10d8e2949"
   3) "name"
   4) "profile1"
   5) "operation"
   6) "profile.update"
```

Note that update profile event will contain only those fields that were updated using
update profile endpoint.

#### Profile remove event

Whenever profile instance is removed from the system, `things` service will generate and
publish new `remove` event. This event will have the following format:

```
1) 1) "1555339429661-0"
2) 1) "id"
   2) "d9d8f31b-f8d4-49c5-b943-6db10d8e2949"
   3) "operation"
   4) "profile.remove"
```

**Note:** Every one of these events will omit fields that were not used or are not
relevant for specific operation. Also, field ordering is not guaranteed, so DO NOT
rely on it.

### Auth Service

For every operation that changes state, the `auth` service publishes an event to the Redis Stream called `mainflux.auth`.
The `operation` field can have one of the following values:

- `org.create` for org creation,
- `org.update` for org update,
- `org.remove` for org removal,
- `org_membership.create` for adding a member to an org,
- `org_membership.update` for changing an org member's role,
- `org_membership.remove` for removing a member from an org,
- `org_invite.create` for inviting a user to an org,
- `org_invite.revoke` for revoking an org invite,
- `org_invite.accept` for accepting an org invite,
- `org_invite.decline` for declining an org invite,
- `api_key.issue` for issuing an API key (the key secret is not included),
- `api_key.revoke` for revoking an API key,
- `session.logout_all` for ending all of a user's sessions,
- `user.login` for starting a session (the user is the actor),
- `user.impersonate` for starting an impersonated session.

### Users Service

For every operation that changes state, the `users` service publishes an event to the Redis Stream called `mainflux.users`.
The `operation` field can have one of the following values:

- `user.register` for registering a user, including through Google, GitHub or OIDC sign-in; for self-registration, registration by invite and sign-in the new user is the actor,
- `user.login_fail` for a login attempt with invalid credentials, carrying the attempted e-mail and no actor,
- `user.update` for user metadata update,
- `user.change_password` for changing a password, by the user or by a platform owner or admin for another user,
- `user.reset_password` for setting a new password through password recovery (the user is the actor),
- `user.enable` for enabling a user,
- `user.disable` for disabling a user,
- `user.assign_admin_role` for assigning the platform admin role,
- `user.unassign_admin_role` for removing the platform admin role,
- `platform_invite.create` for inviting a person to register on the platform; its org invite is recorded by auth as `org_invite.create`,
- `platform_invite.revoke` for revoking a platform invite.

### Certs Service

For every operation that changes state, the `certs` service publishes an event to the Redis Stream called `mainflux.certs`.
Every event carries the certificate `serial` and the `thing_id`, and belongs to the thing's org and group.
The `operation` field can have one of the following values:

- `cert.issue` for issuing a certificate for a thing,
- `cert.rotate` for replacing a thing's certificate with a newly issued one, carrying the replaced certificate as `revoked_serial`,
- `cert.revoke` for revoking a certificate,
- `cert.renew` for renewing an expiring certificate, carrying the replaced certificate as `revoked_serial`; automatic renewals have no actor.

### Webhooks Service

For every operation that changes state, the `webhooks` service publishes an event to the Redis Stream called `mainflux.webhooks`.
Every event carries the webhook `id` and belongs to the org and group of the webhook's thing.
Events never carry the webhook URL or headers, which may hold credentials.
The `operation` field can have one of the following values:

- `webhook.create` for creating a webhook, carrying its `thing_id`, `name` and `metadata`,
- `webhook.update` for updating a webhook, carrying its `name` and `metadata`,
- `webhook.remove` for removing a webhook.

### Notifiers Services

For every operation that changes state, the `smtp-notifier` service publishes an event to the Redis Stream called
`mainflux.smtp-notifier`, and the `smpp-notifier` service to `mainflux.smpp-notifier`.
Every event carries the notifier `id` and belongs to the notifier's org and group.
The `operation` field can have one of the following values:

- `notifier.create` for creating a notifier, carrying its `name`, `contacts` (comma-separated) and `metadata`,
- `notifier.update` for updating a notifier, carrying its `name`, `contacts` and `metadata`,
- `notifier.remove` for removing a notifier.

### Downlinks Service

For every operation that changes state, the `downlinks` service publishes an event to the Redis Stream called `mainflux.downlinks`.
Every event carries the downlink `id` and belongs to the org and group of the downlink's thing.
Events never carry the downlink URL, headers or payload, which may hold credentials.
The `operation` field can have one of the following values:

- `downlink.create` for creating a downlink, carrying its `thing_id`, `name` and `metadata`,
- `downlink.update` for updating a downlink, carrying its `name` and `metadata`,
- `downlink.remove` for removing a downlink.

### Modbus Service

For every operation that changes state, the `modbus` service publishes an event to the Redis Stream called `mainflux.modbus`.
Every event carries the Modbus client `id` and belongs to the org and group of the client's thing.
The `operation` field can have one of the following values:

- `modbus_client.create` for creating a Modbus client, including from an uploaded file, carrying its `thing_id`, `name` and `metadata`,
- `modbus_client.update` for updating a Modbus client, carrying its `name` and `metadata`,
- `modbus_client.remove` for removing a Modbus client.

### Rules Service

For every operation that changes state, the `rules` service publishes an event to the Redis Stream called `mainflux.rules`.
Every event carries the rule, script or rule run `id` and belongs to its org and group.
Events never carry rule conditions and actions or script source code.
The `operation` field can have one of the following values:

- `rule.create` for creating a rule, carrying its `name`, `description` and `thing_ids` (comma-separated, only when things are assigned),
- `rule.update` for updating a rule, carrying its `name` and `description`,
- `rule.assign_things` for assigning things to a rule, carrying their `thing_ids`,
- `rule.unassign_things` for unassigning things from a rule, carrying the `thing_ids` that were actually unassigned,
- `rule.remove` for removing a rule,
- `script.create` for creating a Lua script, carrying its `name` and `description`,
- `script.update` for updating a Lua script, carrying its `name` and `description`,
- `script.remove` for removing a Lua script,
- `rule_run.remove` for removing a rule run.

### Alarms Service

For every operation that changes state, the `alarms` service publishes an event to the Redis Stream called `mainflux.alarms`.
Every event carries the alarm `id` and belongs to the alarm's org and group.
The `operation` field can have one of the following values:

- `alarm.update_status` for changing an alarm's status, carrying the new `status` (`active`, `noted` or `cleared`),
- `alarm.remove` for removing an alarm.

### Shadows Service

For every operation that changes state, the `shadows` service publishes an event to the Redis Stream called `mainflux.shadows`.
Every event carries the `thing_id` and belongs to the thing's org and group.
The `operation` field can have one of the following values:

- `shadow.update_desired_state` for updating a thing's desired state, carrying the resulting desired state as `desired` (JSON),
- `shadow.remove` for removing a thing's shadow.

### Filestore Service

For every operation that changes state, the `filestore` service publishes an event to the Redis Stream called `mainflux.filestore`.
Every event carries the file `name`, `class` and `format`.
Thing file events also carry the `thing_id`, belong to the thing's org and group, and have no actor, since things authenticate with their key.
Group file events belong to the group and its org.
The `operation` field can have one of the following values:

- `thing_file.create` for saving a thing file, carrying its `metadata`,
- `thing_file.update` for updating a thing file's metadata, carrying its `metadata`,
- `thing_file.remove` for removing a thing file,
- `group_file.create` for uploading a group file, carrying its `metadata`,
- `group_file.update` for updating a group file's metadata, carrying its `metadata`,
- `group_file.remove` for removing a group file.

### OTA Service

For every operation that changes state, the `ota` service publishes an event to the Redis Stream called `mainflux.ota`.
Every event carries the OTA update `id` and belongs to the update's org and group.
The `operation` field can have one of the following values:

- `ota_update.create` for creating an OTA update, carrying its `file_name`, `version` and target `thing_ids` (comma-separated),
- `ota_update.retry_failed` for sending the update again to the things where it failed, carrying their `thing_ids`,
- `ota_update.remove` for removing an OTA update.
