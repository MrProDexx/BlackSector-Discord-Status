# Discord Live — v7.0.0

**FiveM · ESX Legacy · QBCore · Standalone · HU / EN**

Discord Rich Presence and an optional automatically updated Discord server-status webhook. Both features operate independently. No Discord bot, bot token, Node.js, database or inventory system is required.

> [!IMPORTANT]
> Rich Presence appears on each player's Discord profile; the webhook updates one shared message in a selected Discord channel. They can be enabled independently. The following settings are safe examples, not the author's personal configuration. Use your own Application ID, invite, website, images and webhook.

## Contents

| Section | Contents |
| --- | --- |
| 1–3 | Features, requirements, installation, languages |
| 4–5 | Discord application, images, Rich Presence settings |
| 6 | Telemetry and timing |
| 7 | Webhook, single status panel, link buttons |
| 8–10 | Commands, integrations, file structure, troubleshooting |
| 11–13 | Complete configuration examples and verification checklist |

## 1. Features and requirements

- Custom Discord application, large/small images, hover text and up to two buttons.
- Five display modes with configurable server name, player count, free slots, ID, activity, district, vehicle, FPS and job.
- English and Hungarian translations, custom district labels and independent webhook language.
- Optional aggregate activity, district and FPS statistics; online count is server-side.
- Persistent single status message with one embed, separated full-width sections and optional link buttons.
- HTTP 429 backoff, pause on 401/403, recreation of deleted messages.
- Timed sampling and updates; no custom per-frame `Wait(0)` loop.

| Environment | Requirement |
| --- | --- |
| FiveM | Working FXServer and GTA V client |
| Standalone | No additional resources |
| ESX job data | `es_extended` |
| QBCore job data | `qb-core` |
| Rich Presence | Discord desktop client, activity sharing enabled and your own Application ID |
| Webhook | Optional Discord webhook and HTTPS connectivity |

## 2. Installation

1. Back up your previous settings. When upgrading from 6.0.0, transfer your values into the new config rather than replacing it with the old file.
2. Copy `esx_discord_live` into your server's `resources` directory.
3. Configure the language, framework, display and Application ID in `config.lua`.
4. Optionally configure channel status reporting in `server/webhook_config.lua`.
5. Add the appropriate startup sequence to `server.cfg`. Use only the example for your environment.

### ESX

```cfg
ensure es_extended
ensure esx_discord_live
```

```lua
Config.Framework = 'esx'
```

### QBCore

```cfg
ensure qb-core
ensure esx_discord_live
```

```lua
Config.Framework = 'qb'
```

### Standalone

```cfg
ensure esx_discord_live
```

```lua
Config.Framework = 'standalone'
Config.ShowJob = false
```

`auto` checks ESX first and then QB. If unavailable, it falls back to standalone and periodically retries during Presence updates. Standalone does not provide framework job data.

## 3. Languages

```lua
Config.Locale = 'en' -- 'hu' for Hungarian
```

`locales/hu.lua` and `locales/en.lua` contain translations and district names. Missing translations fall back to English. To add a language, duplicate the English file, rename its `Locales.en` table, translate values and load the file in the manifest before `shared/common.lua`. Preserve `%d` and `%s` placeholders.

```lua
Config.ZoneNames = { DOWNT = 'Downtown' }
```

`ZoneNames` overrides localized district names. Vehicle names and framework job/grade labels come from the game or framework, not the resource's translations. Unknown districts may use game labels or zone codes.

## 4. Discord Rich Presence

### 4.1. Create a Discord application – step by step

1. Sign in to the [Discord Developer Portal](https://discord.com/developers/applications).
2. Select **New Application** and enter the name you want to display on Discord profiles.
3. Open **General Information** and copy the **Application ID**.
4. Paste it into `Config.DiscordApplicationId` in the resource's `config.lua`, inside quotes. This is not a bot token.
5. In **Rich Presence → Art Assets**, upload a square PNG logo (for example 512 × 512 px), name it `server_logo` and save the changes. Discord's interface labels may change.
6. Optionally upload a second image named `small_logo`. If you do not want a small image, leave `SmallAsset` empty.
7. Enter the exact uploaded asset key in `config.lua`, not the direct PNG URL.
8. Enable activity sharing in the Discord desktop application. If buttons are not visible in your own profile view, also inspect the profile from another Discord account.

```lua
Config.DiscordApplicationId = 'YOUR_APPLICATION_ID'
Config.LargeAsset = 'server_logo'
Config.SmallAsset = ''
```

> [!TIP]
> Large and small image text appears when hovering over the corresponding image. Empty `LargeAssetText` and `SmallAssetText` use automatic localized text. Without a small image, its hover text is not shown.

### 4.2. Links and appearance

Enter your FiveM connection URL (`https://cfx.re/join/...`) in `ConnectUrl` and your Discord invitation in `DiscordInviteUrl`. The invite appears in player Rich Presence only, not the channel status panel. Empty button labels use the selected language; custom labels stay the same regardless of language. The resource clips button labels to 32 characters.

Create an application in the Discord Developer Portal, configure its name, upload Rich Presence assets and copy the Application ID. Enter the ID as a quoted string, not a bot token. Use asset keys, not image URLs.

```lua
Config.PresenceEnabled = true
Config.ServerName = 'My RP Server'
Config.DiscordApplicationId = '' -- your Application ID
Config.LargeAsset = 'server_logo'
Config.SmallAsset = 'small_logo'
Config.ConnectUrl = '' -- your connection URL
Config.DiscordInviteUrl = '' -- your invite
Config.ConnectButtonLabel = '' -- empty = localized
Config.DiscordButtonLabel = ''
```

An empty `ServerName` uses `sv_projectName` / `sv_hostname`. The application name displayed by Discord comes from the Discord application settings; `ShowServerName` controls only the generated Presence text.

| Setting | Example value | Description |
| --- | --- | --- |
| `Locale` | `en` | Language |
| `Framework` | `auto` | `auto`, `esx`, `qb`, `standalone` |
| `ServerName` | empty | Server name override |
| `PresenceEnabled` | true | Enable Rich Presence |
| `DiscordApplicationId` | empty | Your application ID |
| `PresenceMode` | full | Display mode |
| `UpdateIntervalMs` | 30000 | Update interval, 20–300 sec |
| `PresencePageSeconds` | 30 | Page rotation, 20–3600 sec |
| `PresenceMaxChars` | 118 | 16–125 UTF-8 characters |
| `PresenceKeepAliveMs` | 120000 | Resend unchanged text, 30–600 sec |
| `FrameworkRetryMs` | 30000 | Framework recheck, 5–300 sec, aligned to updates |
| `LargeAsset`, `SmallAsset` | empty | Image keys |
| `LargeAssetText`, `SmallAssetText` | empty | Custom hover; empty = automatic |
| `ConnectUrl`, `DiscordInviteUrl` | empty | Button URLs |
| `ConnectButtonLabel`, `DiscordButtonLabel` | empty | Custom labels; empty = localized |

HTTPS is recommended for buttons. The legacy `fivem://connect/` format is accepted by the code for the connect button, but Discord client support may vary. Empty URLs omit the corresponding buttons. Webhook links are HTTPS only.

## 5. Display modes and switches

| Mode | Content |
| --- | --- |
| `full` | Enabled fields by priority, within the character budget |
| `rotating` | Separate server, activity and technical pages |
| `compact` | Short count, activity, server name and free slots; other enabled fields if these are empty |
| `activity` | Activity, vehicle, district and job |
| `server` | Server name, count and free slots |

When no field is available, a neutral FiveM message is used. Full mode may omit fields that do not fit. Rotation follows the actual update cadence. Automatic hover text respects the same visibility flags; custom hover strings override it.

| Switch | Example value | Function |
| --- | --- | --- |
| `ShowServerName` | true | Server name |
| `ShowPlayerCount` | true | Online/max players |
| `ShowFreeSlots` | true | Free slots |
| `ShowServerId` | true | Own server ID |
| `ShowActivity` | true | Current activity |
| `ShowVehicleModel` | true | Vehicle label |
| `ShowDistrict` | true | District |
| `ShowFps` | true | Sampled FPS |
| `ShowJob` | true | Framework job |
| `ShowJobGrade` | true | Grade, when available |

Legacy `ShowEsxJob = false` still disables job display. Activity detection covers walking, running, sprinting, driving, passengers, motorcycles, bicycles, boating, aircraft, swimming and unconscious status.

## 6. Statistics and performance

```lua
Config.EnableAggregateTelemetry = true
Config.TelemetryIntervalMs = 30000
Config.Telemetry = { Activity = true, District = true, Fps = true, ExpireMs = 90000 }
Config.FpsUpdateMs = 1000
Config.StateUpdateMs = 15000
```

- Telemetry is sent at 20–300 sec intervals; expiry is at least three send intervals to prevent premature expiry at slower settings.
- FPS sampling is adjustable from 250 to 10000 ms. It estimates instantaneous FPS from `GetFrameTime()`, rather than measuring an exact multi-frame average.
- Server state refreshes every 5–300 sec and after player joins/leaves.
- The three telemetry fields are independent of each other and of Presence switches. Disable all collection with `EnableAggregateTelemetry = false`.
- Aggregate activity, FPS and zone values are client-reported and may be manipulated; they are not authoritative moderation evidence. The server checks sender, fields, ranges and reporting frequency.
- If both Presence and telemetry FPS are disabled, no FPS sampling runs. No measured resmon benchmark is provided.

## 7. Discord webhook (optional)

### 7.1. Create the webhook

1. Select a text channel on your Discord server for the status message.
2. Open **Edit Channel → Integrations → Webhooks** and create a webhook. Appropriate channel/webhook management permissions are required.
3. Give it a name and optional avatar, then copy its webhook URL.
4. Open `server/webhook_config.lua`. Enable `Enabled` and configure your own URL directly there or through the server-side convar (see below).
5. `Config.ConnectUrl` controls the Connect button; `WebhookConfig.WebsiteUrl` controls the Website button. Use the appropriate URL for each.
6. Restart the resource. The first valid request creates the message; subsequent requests edit it.

### 7.2. URL and security

Create a webhook in the Discord channel settings and configure its URL on the server. Treat the URL as a secret: never put it in `config.lua`, client code, a public repository or a replicated `setr` convar.

```cfg
set discord_live_webhook "YOUR_WEBHOOK_URL"
ensure esx_discord_live
```

```lua
WebhookConfig.Enabled = true
WebhookConfig.Url = '' -- empty = server-side convar
WebhookConfig.Locale = '' -- Config.Locale, or 'hu' / 'en'
WebhookConfig.RefreshSeconds = 90
```

An explicit `Url` takes precedence. Only supported official Discord webhook hosts and a plain webhook URL are accepted; thread/query parameters are not supported. The webhook works without an Application ID.

### 7.3. Webhook settings

| Setting | Example value / purpose |
| --- | --- |
| `Enabled` | false; enable webhook |
| `Url`, `UrlConvar` | empty / `discord_live_webhook` |
| `Locale` | empty = shared language |
| `Username`, `AvatarUrl` | Sender name and avatar; at message creation |
| `Color` | 3447003; RGB integer |
| `Title`, `Description`, `Footer` | empty = automatic/localized |
| `ThumbnailUrl`, `ImageUrl` | empty; optional HTTPS images |
| `RefreshSeconds` | 90; 60–86400 sec |
| `InitialDelaySeconds` | 5; 1–300 sec |
| `ShowPlayerCount`, `ShowFreeSlots`, `ShowTracked` | true; count and samples |
| `ShowActivities`, `ShowRegions`, `ShowAverageFps` | true; aggregates |
| `ShowConnect`, `ShowWebsite`, `ShowTimestamp` | Connect, website, timestamp |
| `WebsiteUrl` | Public HTTPS website |
| `LinkButtons` | `true`: link buttons; `false`: masked links |
| `MaxActivities`, `MaxRegions` | 6 / 3; maximum 14 / 12 |
| `ShowDiscord` | Legacy field; not used by the new webhook layout. |

Disabled telemetry fields are omitted. The first update creates a message via POST; later updates use PATCH, with the message ID stored in a webhook-ID-specific KVP key. Deleted messages (Discord error 10008) are recreated. HTTP 429 waits for the specified retry delay; network/5xx errors trigger a five-minute backoff. Permission errors or other unhandled API errors pause until resource restart. The URL is not logged. Sender name/avatar can only be customized when a new message is created. No individual player IDs or coordinates are posted to the webhook.

> [!IMPORTANT]
> v7 uses a new webhook-ID-specific KVP key. The first v7 startup may create a new status message; manually remove the previous v6 message if necessary.

### 7.4. The new single-panel layout

The final webhook uses **one Discord message and one embed**. Sections are full-width fields rather than side-by-side columns. Line breaks and spacing separate each group.

| Section | Content | Setting |
| --- | --- | --- |
| Header | Title, online status and description | `Title`, `Description` |
| Server overview | Player count, occupancy percentage, free slots | `ShowPlayerCount`, `ShowFreeSlots` |
| Telemetry | Active samples and average FPS | `ShowTracked`, `ShowAverageFps` |
| Player activities | Aggregate activities | `ShowActivities`, `MaxActivities` |
| Most active areas | Aggregate zones | `ShowRegions`, `MaxRegions` |
| Footer | Custom text and optional timestamp | `Footer`, `ShowTimestamp` |
| Buttons | Connect and Website | `ShowConnect`, `ShowWebsite`, `LinkButtons` |

When activity and zone samples are not available, a single waiting message replaces both empty statistics lists. Disabling aggregate telemetry omits its sections entirely. The online indicator means that the running resource generated the status; an offline indicator is not guaranteed after server shutdown.

### 7.5. Colors, images and buttons

`Color` controls the embed's left accent bar, not the text color. Discord controls text colors, font sizes, actual width and layout. The thumbnail and large image can be used together.

| Color | Lua value |
| --- | --- |
| Red | `0xE74C3C` |
| Blue | `0x3498DB` |
| Green | `0x2ECC71` |
| Purple | `0x9B59B6` |
| Orange | `0xE67E22` |

Webhook `AvatarUrl`, `ThumbnailUrl` and `ImageUrl` must be publicly reachable HTTPS image URLs. `ThumbnailUrl` is the small upper-right image, `ImageUrl` is the large bottom image and `AvatarUrl` is the webhook sender avatar. These are not Discord Rich Presence asset keys. Empty optional embed image fields omit the images; an empty avatar uses the webhook's default.

```lua
WebhookConfig.ShowConnect = true
WebhookConfig.ShowWebsite = true
WebhookConfig.WebsiteUrl = 'https://example.com'
WebhookConfig.LinkButtons = true
```

Buttons are native Discord URL buttons, not bot interactions. If Discord rejects them (HTTP 400), the resource retries using named Markdown links. `LinkButtons = false` selects that mode directly. Empty or invalid links are omitted. Webhook buttons require HTTPS, not `fivem://` URLs. Button captions come from the webhook locale (`connect`, `webhook_website`), not the Rich Presence button settings. The Discord invite is not included in the status message even if the legacy `ShowDiscord` field is true.

> [!NOTE]
> `Username` and `AvatarUrl` are sent only when creating a message. To change them on an existing status message, delete that message and restart the resource or wait for the next update. Other embed settings update when the message is next edited.

## 8. Commands and developer interfaces

```lua
Config.Commands = { Preview = 'discordstatus', Status = 'szerver', Notify = true }
```

| Command | Function |
| --- | --- |
| `/discordstatus` | Local Presence preview in F8 console |
| `/szerver` | Player count and free slots; console and optional GTA notification |

An empty command name disables that command. `Notify = false` disables only GTA notifications. The server console accepts the status command without a slash.

Replicated state available to other resources:

```lua
local online = GlobalState.discordLiveOnline
local slots = GlobalState.discordLiveSlots
local name = GlobalState.discordLiveName
```

Values may be `nil` before initialization. No public exports, imports or framework callbacks are provided. Internal events: `esx_discord_live:telemetry` (client → server; `activity`, `zone`, `fps`) and `esx_discord_live:server_status` (server → client; `name`, `online`, `slots`, `free`). These are not public APIs; do not send fabricated telemetry.

## 9. File structure

```text
esx_discord_live/
├── fxmanifest.lua
├── config.lua
├── locales/{en,hu}.lua
├── shared/common.lua
├── client/{main,presence_format}.lua
├── server/{main,webhook,webhook_config}.lua
├── README_HU.md
└── README_EN.md
```

## 10. Troubleshooting, updates and testing

| Problem | Check |
| --- | --- |
| No Presence | Application ID, Discord desktop, activity sharing, `PresenceEnabled` |
| Missing image | Application and asset keys, Discord processing time |
| Missing job | Framework startup order, `Framework`, `ShowJob`, loaded character |
| No webhook | `Enabled`, URL/convar, channel permissions, HTTP status |
| No activities/FPS | Telemetry switches and timing; at least one report |
| Duplicate status message | Old v6 message, changed webhook or missing KVP |
| Language not changing | `Config.Locale`, independent `WebhookConfig.Locale`, restart |

After changes, run `restart esx_discord_live`. Preserve your settings, locales and server-only webhook configuration when upgrading. The manifest excludes those files and both READMEs from Asset Escrow; actual protection is applied through the CFX Portal.

This guide describes the inspected v7.0.0 single-embed source. Verify the actual Presence, message update and configuration on your own server. The documentation does not modify the resource.

## 11. Complete `config.lua` example

This is a safe, copyable example. Fill in your own ID and relevant links; with an empty Application ID, Presence does not start, but the webhook can still work independently. Personal test settings are not included.

```lua
Config = {}
Config.Locale = 'en'
Config.Framework = 'auto'
Config.ServerName = ''
Config.PresenceEnabled = true
Config.DiscordApplicationId = ''
Config.PresenceMode = 'full'
Config.UpdateIntervalMs = 30000
Config.PresencePageSeconds = 30
Config.PresenceMaxChars = 118
Config.PresenceKeepAliveMs = 120000
Config.FrameworkRetryMs = 30000
Config.ShowServerName = true
Config.ShowPlayerCount = true
Config.ShowFreeSlots = true
Config.ShowServerId = true
Config.ShowActivity = true
Config.ShowVehicleModel = true
Config.ShowDistrict = true
Config.ShowFps = true
Config.ShowJob = true
Config.ShowJobGrade = true
Config.LargeAsset = ''
Config.SmallAsset = ''
Config.LargeAssetText = ''
Config.SmallAssetText = ''
Config.ConnectUrl = ''
Config.DiscordInviteUrl = ''
Config.ConnectButtonLabel = ''
Config.DiscordButtonLabel = ''
Config.Commands = { Preview = 'discordstatus', Status = 'szerver', Notify = true }
Config.EnableAggregateTelemetry = true
Config.TelemetryIntervalMs = 30000
Config.Telemetry = { Activity = true, District = true, Fps = true, ExpireMs = 90000 }
Config.FpsUpdateMs = 1000
Config.StateUpdateMs = 15000
Config.ZoneNames = {}
```

## 12. Complete `server/webhook_config.lua` example

The webhook is disabled in this safe example. After creating your own webhook, set `Enabled` to `true`, supply its URL in the file or a server-only `set` convar, and customize the appearance fields. An empty title uses the server name; an empty description, sender name and footer use locale defaults.

```lua
WebhookConfig = {
    Enabled = false,
    Url = '',
    UrlConvar = 'discord_live_webhook',
    Locale = '',
    Username = '',
    AvatarUrl = '',
    Color = 0xE74C3C,
    Title = '',
    Description = '',
    Footer = '',
    ThumbnailUrl = '',
    ImageUrl = '',
    RefreshSeconds = 90,
    InitialDelaySeconds = 5,
    ShowPlayerCount = true,
    ShowFreeSlots = true,
    ShowTracked = true,
    ShowActivities = true,
    ShowRegions = true,
    ShowAverageFps = true,
    ShowConnect = true,
    ShowWebsite = true,
    ShowTimestamp = true,
    WebsiteUrl = '',
    LinkButtons = true,
    ShowDiscord = false,
    MaxActivities = 6,
    MaxRegions = 3
}
```

## 13. First test and pre-release verification

1. Check the resource folder name and startup order. Set `sv_maxclients` in server.cfg to the appropriate capacity for your server.
2. Enter your own Application ID and exact asset names. For the webhook, create your own webhook and use its private URL separately.
3. Start or restart the resource:

```cfg
refresh
ensure esx_discord_live
```

After changes:

```cfg
restart esx_discord_live
```

4. Join the server. Check the F8 preview printed by the `/discordstatus` chat command, and try `/szerver`.
5. Inspect profile images, labels and buttons in Discord. Walk, drive and change districts; allow a Presence update to occur.
6. Check the webhook: the player count is server-side; activity samples only appear after the first valid client report. The initial client reporting attempt occurs approximately six seconds after startup, followed by the configured interval. The next webhook refresh displays the resulting data.
7. Verify that the same single embed is edited rather than new messages being created. Test the Connect and Website buttons and both languages.

### Common issues in detail

| Symptom | Action |
| --- | --- |
| `No data` / zero active samples | Check client F8 errors and `EnableAggregateTelemetry`, `Telemetry` and `TelemetryIntervalMs`. Wait for the next client report and webhook refresh. |
| Incorrect maximum player count | The resource reads `sv_maxclients`, not the Application ID or webhook configuration. |
| HTTP 400 | Check image and link URLs; rejected buttons fall back to named links. If retrying fails, fix the configuration and restart. |
| HTTP 401 / 403 | Verify the webhook still exists, its token is valid and the channel is accessible. Restart the resource. |
| HTTP 429 | Do not reduce the refresh interval. The resource waits for the retry delay provided by Discord. |
| HTTP 404 | Deleted messages (10008) are recreated; a deleted webhook requires a new URL. |
| `GetResourceKvp` nil error | Use the corrected v7 single-embed revision, which reads message IDs with `GetResourceKvpString`. |
| Website button missing | Check `ShowWebsite`, `WebsiteUrl`, HTTPS and `LinkButtons`; a named-link fallback may appear inside the embed. |
| Text wrapping or width differs | The final revision uses full-width fields inside one embed; Discord and screen size still control wrapping. |
| Webhook name or avatar not updating | These are only sent on message creation; see section 7.5. |
| No offline indicator | This is not an external uptime monitor; the last successful message may remain after shutdown. |

> [!WARNING]
> Before publicly distributing the resource on GitHub, Tebex or CFX, remove your actual webhook URL and private test settings from the resource configuration as well. If a webhook URL was exposed, replace it in Discord. These READMEs contain examples only. This documentation does not change the source files.

<!-- blacksector:rich-format-v1 -->
