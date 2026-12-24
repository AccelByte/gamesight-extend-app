# Gamesight Extend apps

Connects [AccelByte Gaming Services (AGS)](https://docs.accelbyte.io/gaming-services/) to
[Gamesight](https://gamesight.io), the marketing attribution platform, as two
[AGS Extend](https://docs.accelbyte.io/gaming-services/modules/foundations/extend/) apps.

## Why this exists

Gamesight tells a studio which campaigns, creators and channels brought in its players. To do that,
it needs the game's player events: who registered, who came back, who paid. A studio on AGS would
otherwise have to send those events from its own game servers, and also remove the data again when
a player asks for it under GDPR.

These apps do both inside AGS, with no change to the game client or servers:

- **Event pipe** sends registrations, logins and purchases to Gamesight as they happen in AGS, only
  for players who agreed to it.
- **GDPR app** exports or deletes a player's Gamesight data whenever the player makes a personal data
  request or deletes their account in AGS.

## The two apps

| App | Folder | Extend app type | What it does |
| --- | --- | --- | --- |
| Event pipe | [`event-handler/`](event-handler/README.md) | Event Handler | Receives AGS IAM login events and AGS Platform purchase events, checks the player's consent in AGS Legal, and sends registration, login and purchase events to the Gamesight Measurement API. |
| GDPR app | [`gdpr-app/`](gdpr-app/README.md) | Override | Called by AGS GDPR. Returns the player's Gamesight events and touchpoints for a data request, and asks Gamesight to remove the player for an account deletion or a platform account closure. |

Both apps use the shared packages `pkg/gamesight` (the Gamesight API client) and `pkg/config` (the
mapping from AGS namespaces to Gamesight games). Each folder's README covers its rules, environment
variables and limitations in detail.

## How it works

1. A player logs in or buys something in a game on AGS.
2. AGS publishes the event, and Extend delivers it to the event pipe over gRPC.
3. The event pipe skips it unless the game namespace is mapped to a Gamesight game, the platform is
   enabled and the player has accepted the consent policy in AGS Legal.
4. The event pipe sends the event to Gamesight. A player's first consented login also sends their
   registration, with the transaction ID `registration:<userId>`, so Gamesight counts it once.
5. Later, the player requests their data or deletes their account. AGS GDPR calls the GDPR app for
   each of the player's accounts.
6. The GDPR app reads or removes the player's data in Gamesight, using the same game-namespace user
   ID the event pipe sent.

## Before you start

- An AGS studio with a game namespace, and access to AGS Extend in it.
- A Gamesight game, and two Gamesight API keys for it: one with the **GDPR** scope (GDPR app) and
  one **In-Game Integration** key (event pipe). Only a Gamesight organization admin can create keys.
- An AGS Legal policy that players accept to allow Gamesight tracking. The event pipe needs its
  base policy ID.
- An IAM client for the event pipe with `ADMIN:NAMESPACE:{namespace}:LEGAL [READ]`, to check
  consent.
- The [AGS CLI](https://github.com/AccelByte/accelbyte-ags-cli) and Docker, to build and deploy.

## Set up

1. Map each game namespace to its Gamesight game in `GAMESIGHT_NAMESPACES` (see
   [Configuration](#configuration)).
2. Create and deploy the GDPR app as an Override app in the game namespace, with the GDPR key as an
   Extend secret. See [`gdpr-app/README.md`](gdpr-app/README.md#deploy-on-extend).
3. Register the GDPR app with AGS GDPR, in the studio namespace (Shared Cloud) or the publisher
   namespace (Private Cloud). See [`gdpr-app/README.md`](gdpr-app/README.md#register-the-app-with-ags-gdpr).
4. Create and deploy the event pipe as an Event Handler in the same game namespace, with the ingest
   key, the IAM client and the consent policy ID. See
   [`event-handler/README.md`](event-handler/README.md#deploy-on-extend).
5. Log in as a test player who accepted the consent policy, and check that the registration and
   login events show in Gamesight's event monitor.

Build an image from the repository root, with the Dockerfile of the app:

```sh
ags extend image-upload --namespace <ns> --app <app> --image-tag <tag> \
  --work-dir . --dockerfile gdpr-app/Dockerfile --login        # or event-handler/Dockerfile
```

## Configuration

`GAMESIGHT_NAMESPACES` maps each AGS **game namespace** that uses Gamesight to its Gamesight game.
API keys are not written in this value. It names the environment variables (Extend secrets) that
hold them.

```json
{
  "studioa-game1": { "gameId": 1234, "gdprKeyEnv": "GAMESIGHT_GDPR_KEY_GAME1", "ingestKeyEnv": "GAMESIGHT_INGEST_KEY_GAME1" },
  "studioa-game2": { "gameId": 5678, "gdprKeyEnv": "GAMESIGHT_GDPR_KEY_GAME2", "ingestKeyEnv": "GAMESIGHT_INGEST_KEY_GAME2" }
}
```

| Field | Used by | Notes |
| --- | --- | --- |
| `gameId` | both | Gamesight game ID |
| `gdprKeyEnv` | GDPR app | Env var holding a Gamesight API key with the **GDPR** scope |
| `ingestKeyEnv` | event pipe | Env var holding the **In-Game Integration** API key |

Use the **same value in both apps**. A game the event pipe sends to Gamesight but the GDPR app
doesn't know would keep data that a deletion request never removes.

Namespaces not in the mapping are skipped; the studio namespace is never mapped. The user ID sent to
Gamesight is the player's user ID **in that game namespace**, so the GDPR app deletes exactly what
the event pipe sent.

Gamesight Dedicated environments use their own hosts: set `GAMESIGHT_REPORTING_URL` and
`GAMESIGHT_INGEST_URL`.

The other settings belong to one app each: see the Environment section of
[`event-handler/README.md`](event-handler/README.md#environment) and
[`gdpr-app/README.md`](gdpr-app/README.md#environment).

## Privacy

- Nothing is sent for a player who hasn't accepted the consent policy, or when AGS Legal can't be
  reached.
- A player's Gamesight data is removed when they delete their AGS account.
- Logs carry the namespace, never the player's user ID or platform user ID, at the default log
  level.
- Neither app needs an endpoint outside the Extend cluster; keep their ports internal.

## Known limitations

- **Player IP address.** Extend delivers AGS events without the login IP, so the event pipe sends no
  `ip`, and Gamesight records the cluster's egress address instead. Country comes from the login
  location AGS resolves.
- **Registration time** is the player's first consented login, not the moment the account was
  created.
- **Refunds and chargebacks** are not forwarded.
- **Platform account closure** reaches the GDPR app only when AGS GDPR finds it in the publisher
  namespace, so an app deployed in a game namespace doesn't get it yet.

## Repository layout

```
event-handler/   Event pipe: handlers, consent check, protos and generated gRPC code
gdpr-app/        GDPR app: GDPR SDK handlers
pkg/config/      GAMESIGHT_NAMESPACES parsing
pkg/gamesight/   Gamesight Measurement and GDPR API client
```

## Development

```sh
go test ./...
go vet ./...
```

Requires Go 1.26 (with `GOTOOLCHAIN=auto`, the `go` command downloads it). Each app's README shows
how to run it locally and call it with `grpcurl`.

## License

MIT, see [LICENSE](LICENSE).
