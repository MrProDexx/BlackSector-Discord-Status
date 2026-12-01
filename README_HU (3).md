# Discord Live — v7.0.0

**FiveM · ESX Legacy · QBCore · Standalone · HU / EN**

Discord Rich Presence és opcionális, automatikusan frissülő Discord szerverstátusz webhook. A két funkció egymástól függetlenül használható. Nincs szükség Discord botra, bot tokenre, Node.js-re, SQL-re vagy inventory rendszerre.

> [!IMPORTANT]
> A Rich Presence a játékos Discord-profilján jelenik meg; a webhook a kijelölt Discord-csatornában frissít egy közös üzenetet. Külön kapcsolhatóak. Az alábbi konfigurációk biztonságos példák, nem a készítő személyes beállításai. A saját Application ID-dat, meghívódat, weboldaladat, logóidat és webhookodat használd.

## Tartalomjegyzék

| Fejezet | Tartalom |
| --- | --- |
| 1–3 | Funkciók, követelmények, telepítés, nyelvek |
| 4–5 | Discord alkalmazás, képek, Rich Presence konfiguráció |
| 6 | Telemetria és időzítés |
| 7 | Webhook, egyetlen státuszpanel, linkgombok |
| 8–10 | Parancsok, integráció, fájlstruktúra, hibakeresés |
| 11–13 | Teljes konfigurációs minták és ellenőrzőlista |

## 1. Funkciók és követelmények

- Egyedi Discord alkalmazás, nagy/kis kép, hover szövegek és legfeljebb két gomb.
- Öt megjelenítési mód; konfigurálható létszám, szabad helyek, szervernév, ID, aktivitás, terület, jármű, FPS és munka.
- Magyar és angol feliratok, egyedi területnevek, külön választható webhooknyelv.
- Opcionális, összesített aktivitási, terület- és FPS-statisztika; az online létszám szerveroldali.
- Egyetlen Discord státuszüzenet, egyetlen rendezett embed, teljes szélességű szakaszok és opcionális linkgombok; tartós üzenetazonosító-mentés.
- HTTP 429 várakozás, 401/403 esetén leállítás, törölt üzenet újralétrehozása.
- Időzített működés, nincs képkockánként futó saját `Wait(0)` ciklus.

| Környezet | Követelmény |
| --- | --- |
| FiveM | Működő FXServer és GTA V kliens |
| Standalone | Nincs további resource |
| ESX munkaadatok | `es_extended` |
| QBCore munkaadatok | `qb-core` |
| Rich Presence | Discord asztali kliens, engedélyezett aktivitásmegosztás, saját Application ID |
| Webhook | Opcionális Discord webhook és HTTPS elérés |

## 2. Telepítés

1. Mentsd el a régi beállításaidat. A 6.0.0-ról frissítve ne másold felül az új config teljes tartalmát a régivel.
2. Helyezd az `esx_discord_live` mappát a szerver `resources` könyvtárába.
3. A `config.lua` fájlban állítsd be a nyelvet, keretrendszert, megjelenítést és a Discord Application ID-t.
4. Ha szeretnél csatornába küldött szerverstátuszt, külön állítsd be a `server/webhook_config.lua` fájlt.
5. A `server.cfg` fájlban add meg az indítási sorrendet; csak a saját környezetedhez tartozó példát használd.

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

Az `auto` mód először ESX-et, majd QB-t keres. Ha a framework még nem érhető el, standalone működésre vált, és a Presence frissítésekor időszakosan újrapróbálja. A standalone mód nem ad framework munkaadatot.

## 3. Nyelvek

```lua
Config.Locale = 'hu' -- 'en' az angolhoz
```

A `locales/hu.lua` és `locales/en.lua` tartalmazza a rendszer feliratait és a területneveket. Hiányzó fordításnál angol fallback működik. Új nyelvhez másold az angol fájlt, nevezd át a `Locales.en` táblát, fordítsd le az értékeket, majd a manifestben a `shared/common.lua` előtt töltsd be. A `%d` és `%s` helykitöltőket változatlanul hagyd.

```lua
Config.ZoneNames = { DOWNT = 'Belváros' }
```

A `ZoneNames` felülírja a nyelvi területneveket. A játék saját járműfeliratai és framework job/rangcímkéi a külső rendszerből érkeznek; ezeket a resource nem fordítja át. Az ismeretlen terület játékból érkező feliratot vagy zónakódot használhat.

## 4. Discord Rich Presence

### 4.1. Discord alkalmazás létrehozása – lépésről lépésre

1. Jelentkezz be a [Discord Developer Portal](https://discord.com/developers/applications) oldalra.
2. Válaszd a **New Application** lehetőséget, és add meg azt a nevet, amelyet a Discord profilokon látni szeretnél.
3. Nyisd meg az alkalmazás **General Information** oldalát, és másold ki az **Application ID** mezőt.
4. A resource `config.lua` fájljában a `Config.DiscordApplicationId` mezőbe illeszd be, idézőjelek közé. Az azonosító nem bot token.
5. A **Rich Presence → Art Assets** felületen tölts fel egy négyzetes PNG-logót (például 512 × 512 px), és nevezd el `server_logo` néven. Mentsd a változtatásokat. A Discord felületének elnevezése változhat.
6. Opcionálisan tölts fel egy második képet `small_logo` néven. Ha nem szeretnél kis képet, hagyd a `SmallAsset` mezőt üresen.
7. A `config.lua` fájlban a feltöltött asset pontos kulcsnevét add meg. Ide nem közvetlen PNG-link kell.
8. Engedélyezd a Discord asztali alkalmazás aktivitásmegosztását, és ellenőrizd a profilod egy másik Discord-fiókból is, ha a saját nézetben nem látszanak a gombok.

```lua
Config.DiscordApplicationId = 'SAJAT_APPLICATION_ID'
Config.LargeAsset = 'server_logo'
Config.SmallAsset = ''
```

> [!TIP]
> A nagy logó és kis logó felirata az egér fölé vitelekor jelenik meg. Ha `LargeAssetText` vagy `SmallAssetText` üres, a script automatikus, lokalizált szöveget használ. A kis kép hiányában a hozzá tartozó felirat nem jelenik meg.

### 4.2. Linkek és megjelenés beállítása

A FiveM szervered csatlakozási linkjét (`https://cfx.re/join/...`) a `ConnectUrl` mezőbe írd. A Discord meghívót a `DiscordInviteUrl` mezőbe. A Discord-meghívó csak a játékos profilján jelenik meg, nem a csatorna státuszpaneljén. Az üres gombfeliratok automatikusan a választott nyelvet használják; a saját feliratok minden nyelven változatlanok maradnak. A resource a gombfeliratokat legfeljebb 32 karakterre rövidíti.

A Discord Developer Portalon hozz létre alkalmazást, állítsd be a nevét, a Rich Presence képeihez tölts fel asseteket, és másold ki az Application ID-t. Az ID-t idézőjeles szövegként add meg, ne bot tokenként. A képek kulcsneveit írd be, ne a képek URL-jét.

```lua
Config.PresenceEnabled = true
Config.ServerName = 'My RP Server'
Config.DiscordApplicationId = '' -- saját Application ID
Config.LargeAsset = 'server_logo'
Config.SmallAsset = 'small_logo'
Config.ConnectUrl = '' -- saját csatlakozási URL
Config.DiscordInviteUrl = '' -- saját meghívó
Config.ConnectButtonLabel = '' -- üres = locale
Config.DiscordButtonLabel = ''
```

Üres `ServerName` esetén a resource a `sv_projectName` / `sv_hostname` értékét használja. Az alkalmazás megjelenített neve a Discord alkalmazásbeállításától függ. A `ShowServerName` a resource által generált szöveget szabályozza, nem az alkalmazás nevét.

| Mező | Példaérték | Jelentés |
| --- | --- | --- |
| `Locale` | `hu` | Nyelv |
| `Framework` | `auto` | `auto`, `esx`, `qb`, `standalone` |
| `ServerName` | üres | Szervernév felülírása |
| `PresenceEnabled` | true | Rich Presence engedélyezése |
| `DiscordApplicationId` | üres | Saját alkalmazásazonosító |
| `PresenceMode` | full | Megjelenítési mód |
| `UpdateIntervalMs` | 30000 | Frissítés, 20–300 mp |
| `PresencePageSeconds` | 30 | Rotáció, 20–3600 mp |
| `PresenceMaxChars` | 118 | 16–125 UTF-8 karakter |
| `PresenceKeepAliveMs` | 120000 | Változatlan szöveg ismételt küldése, 30–600 mp |
| `FrameworkRetryMs` | 30000 | Framework újraellenőrzése, 5–300 mp, Presence frissítéshez igazodva |
| `LargeAsset`, `SmallAsset` | üres | Képkulcsok |
| `LargeAssetText`, `SmallAssetText` | üres | Egyedi hover; üresen automatikus |
| `ConnectUrl`, `DiscordInviteUrl` | üres | Gombok URL-jei |
| `ConnectButtonLabel`, `DiscordButtonLabel` | üres | Egyedi felirat; üresen fordítás |

A gombokhoz HTTPS URL ajánlott. A csatlakozásnál a korábbi `fivem://connect/` formátumot is elfogadja a kód, de Discord kliensoldali elfogadása eltérhet. Üres URL esetén nincs gomb. A webhook csak HTTPS hivatkozásokat jelenít meg.

## 5. Megjelenítési módok és kapcsolók

| Mód | Tartalom |
| --- | --- |
| `full` | Engedélyezett mezők prioritás szerint, a karakterhatáron belül |
| `rotating` | Szerveradatok, aktivitási adatok és technikai adatok külön oldalakon |
| `compact` | Rövid létszám, aktivitás, szervernév, szabad hely; ha üresek, egyéb engedélyezett adatok |
| `activity` | Aktivitás, jármű, terület, munka |
| `server` | Szervernév, létszám és szabad hely |

Ha nincs megjeleníthető mező, semleges FiveM szöveg jelenik meg. A hosszkorlát miatt a `full` módban egyes mezők kimaradhatnak. A rotáció időzítése a tényleges frissítési ütemhez igazodik. Az automatikus hover szöveg ugyanazokat a kapcsolókat követi; egyedi hover szöveg ezt felülírja.

| Kapcsoló | Példaérték | Funkció |
| --- | --- | --- |
| `ShowServerName` | true | Szervernév |
| `ShowPlayerCount` | true | Online/maximum létszám |
| `ShowFreeSlots` | true | Szabad helyek |
| `ShowServerId` | true | Saját szerver-ID |
| `ShowActivity` | true | Aktuális tevékenység |
| `ShowVehicleModel` | true | Jármű felirata |
| `ShowDistrict` | true | Terület |
| `ShowFps` | true | Mintavételes FPS |
| `ShowJob` | true | Framework munka |
| `ShowJobGrade` | true | Munka rangja, ha elérhető |

Régi konfigurációból megmaradt `ShowEsxJob = false` a munka megjelenítését továbbra is letiltja. Az aktivitásfelismerés gyaloglást, futást, sprintet, vezetést, utazást, motorozást, kerékpározást, hajózást, repülést, úszást és eszméletlen állapotot kezel.

## 6. Statisztika és teljesítmény

```lua
Config.EnableAggregateTelemetry = true
Config.TelemetryIntervalMs = 30000
Config.Telemetry = { Activity = true, District = true, Fps = true, ExpireMs = 90000 }
Config.FpsUpdateMs = 1000
Config.StateUpdateMs = 15000
```

- A telemetria 20–300 mp között küldhető; a lejárat legalább három küldési intervallum, ezért hosszabb intervallumnál sem jár le idő előtt.
- Az FPS mintavétel 250–10000 ms között állítható. A `GetFrameTime()` pillanatnyi értékéből számít, nem több képkocka pontos átlagát méri.
- A szerver létszámállapota 5–300 mp között frissíthető; belépés/kilépés után is frissül.
- A három telemetria mező egymástól és a Presence kapcsolóitól független. Teljes letiltás: `EnableAggregateTelemetry = false`.
- Az összesített aktivitás, FPS és zóna kliensjelentés, manipulálható, nem hiteles adminisztrációs bizonyíték. A szerver ellenőrzi a küldőt, az adatmezőket, tartományokat és küldési gyakoriságot.
- Ha mind a Presence FPS és a telemetria FPS ki van kapcsolva, nincs FPS-mintavétel. Nincs mért resmon benchmark.

## 7. Discord webhook (opcionális)

### 7.1. Webhook létrehozása

1. A Discord szervereden válassz egy szöveges csatornát a státusz számára.
2. Nyisd meg a **Csatorna szerkesztése → Integrációk → Webhookok** menüt, és hozz létre egy webhookot. Ehhez megfelelő csatorna-/webhookkezelési jogosultság kell.
3. Adj neki nevet és opcionálisan profilképet, majd másold ki a webhook URL-jét.
4. Nyisd meg a `server/webhook_config.lua` fájlt. Kapcsold be az `Enabled` mezőt, és állítsd be a saját URL-t közvetlenül ott vagy a szerveroldali convarban (lásd alább).
5. A `Config.ConnectUrl` mező a csatlakozás, a `WebhookConfig.WebsiteUrl` a weboldal gombját vezérli. A két funkcióhoz külön linket használj.
6. Indítsd újra a resource-t. Az első érvényes kérés létrehozza az üzenetet; a későbbi kérések szerkesztik.

### 7.2. URL és biztonság

Discord csatorna beállításainál hozz létre webhookot, másold ki az URL-jét, majd szerveroldalon add meg. A webhook URL titkos: soha ne tedd a `config.lua` fájlba, klienskódba, nyilvános repositoryba vagy `setr` convarba.

```cfg
set discord_live_webhook "SAJAT_WEBHOOK_URL"
ensure esx_discord_live
```

```lua
WebhookConfig.Enabled = true
WebhookConfig.Url = '' -- üresen a szerveroldali convarból olvas
WebhookConfig.Locale = '' -- Config.Locale, vagy 'hu' / 'en'
WebhookConfig.RefreshSeconds = 90
```

A közvetlen `Url` mező elsőbbséget élvez. Csak a támogatott hivatalos Discord webhook végpont és egyszerű webhook URL használható; thread/query paraméteres URL nem támogatott. A webhookot Application ID nélkül is használhatod.

### 7.3. Webhook beállítások

| Mező | Példaérték / funkció |
| --- | --- |
| `Enabled` | false; webhook engedélyezése |
| `Url`, `UrlConvar` | üres / `discord_live_webhook` |
| `Locale` | üres = közös nyelv |
| `Username`, `AvatarUrl` | küldő neve és képe; új üzenetnél |
| `Color` | 3447003; RGB egész szám |
| `Title`, `Description`, `Footer` | üres = automatikus vagy fordított |
| `ThumbnailUrl`, `ImageUrl` | üres; opcionális HTTPS képek |
| `RefreshSeconds` | 90; 60–86400 mp |
| `InitialDelaySeconds` | 5; 1–300 mp |
| `ShowPlayerCount`, `ShowFreeSlots`, `ShowTracked` | true; létszám és minták |
| `ShowActivities`, `ShowRegions`, `ShowAverageFps` | true; összesítés |
| `ShowConnect`, `ShowWebsite`, `ShowTimestamp` | Csatlakozás, weboldal, időbélyeg |
| `WebsiteUrl` | Nyilvános HTTPS weboldal |
| `LinkButtons` | `true`: linkgombok; `false`: feliratos linkek |
| `MaxActivities`, `MaxRegions` | 6 / 3; maximum 14 / 12 |
| `ShowDiscord` | Régi kompatibilitási mező; az új webhook elrendezés nem használja. |

Kikapcsolt telemetria esetén az ahhoz tartozó mezők nem jelennek meg. A webhook első alkalommal POST-tal hozza létre az üzenetet, majd PATCH-csel frissíti, KVP-ben webhook ID szerint tárolva az üzenetazonosítót. Az üzenet törlésekor (Discord 10008) új üzenet készül. 429 esetén kivárja a Discord által megadott időt, hálózati/5xx hibánál öt perc szünetet tart. Jogosultsági vagy más nem kezelhető API-hibánál a következő resource restartig szünetel. Nem írja ki a webhook URL-jét a logba. A küldő avatar/neve csak új üzenet létrehozásakor állítható. A rendszer nem küld egyéni játékosazonosítót vagy koordinátát a webhookba.

> [!IMPORTANT]
> A v7 új, webhook ID-hoz kötött KVP kulcsot használ. Az első v7 indítás új státuszüzenetet hozhat létre; a régi v6 státuszüzenetet szükség esetén kézzel töröld.

### 7.4. Az új, egyetlen státuszpanel felépítése

A végleges webhook **egyetlen Discord üzenetet és egyetlen embedet** használ. A szakaszok teljes szélességű mezők, nem egymás melletti oszlopok. A mezők között külön sortörések és térközök választják el az adatokat.

| Szakasz | Tartalom | Kapcsoló |
| --- | --- | --- |
| Fejléc | Cím, online állapot és leírás | `Title`, `Description` |
| Szerver – áttekintés | Játékoslétszám, százalékos kihasználtság, szabad helyek | `ShowPlayerCount`, `ShowFreeSlots` |
| Telemetria | Aktív minták és átlagos FPS | `ShowTracked`, `ShowAverageFps` |
| Játékosaktivitások | Összesített aktivitás | `ShowActivities`, `MaxActivities` |
| Legnépszerűbb területek | Összesített zónák | `ShowRegions`, `MaxRegions` |
| Lábléc | Egyedi szöveg és opcionális időbélyeg | `Footer`, `ShowTimestamp` |
| Gombok | Csatlakozás és Weboldal | `ShowConnect`, `ShowWebsite`, `LinkButtons` |

Ha nincs még aktivitási és zónaadat, közös várakozó szöveg jelenik meg ahelyett, hogy két üres statisztikai listát küldene. A telemetria teljes kikapcsolásakor az ehhez tartozó szakaszok kimaradnak. Az online jelzés azt jelenti, hogy a futó resource sikeresen állította elő a státuszt; szerverleálláskor nem garantált az offline állapot megjelenítése.

### 7.5. Színek, képek, gombok

A `Color` az embed bal oldali színes sávja, nem a szöveg színe. A szövegszínt, betűméretet, pontos szélességet és tördelést a Discord kliens vezérli. A megadott nagy kép és miniatűr egyszerre is használható.

| Szín | Lua érték |
| --- | --- |
| Piros | `0xE74C3C` |
| Kék | `0x3498DB` |
| Zöld | `0x2ECC71` |
| Lila | `0x9B59B6` |
| Narancs | `0xE67E22` |

A webhook `AvatarUrl`, `ThumbnailUrl` és `ImageUrl` értékei nyilvánosan elérhető HTTPS képlinkek legyenek. A `ThumbnailUrl` a jobb felső kis kép, az `ImageUrl` az alsó nagy kép, az `AvatarUrl` a webhook küldőjének képe. Ezek nem Discord Rich Presence assetnevek. Üresen a két opcionális embedkép kimarad; az avatar a webhook saját alapértelmezését használja.

```lua
WebhookConfig.ShowConnect = true
WebhookConfig.ShowWebsite = true
WebhookConfig.WebsiteUrl = 'https://example.com'
WebhookConfig.LinkButtons = true
```

A gombok valódi Discord URL-gombok, nem botinterakciók. Ha a Discord elutasítja őket (HTTP 400), a resource feliratos Markdown-linkekkel próbálkozik újra. `LinkButtons = false` közvetlenül ezt a módot választja. Érvénytelen vagy üres linket nem jelenít meg. A webhook nem támogat `fivem://` URL-gombot, csak HTTPS-t. A két gomb szövege a webhook locale fájljából érkezik (`connect`, `webhook_website`), nem a Rich Presence gombfeliratából. A Discord-meghívó nem kerül a státuszüzenetbe még akkor sem, ha a régi `ShowDiscord` mező igaz.

> [!NOTE]
> A `Username` és az `AvatarUrl` csak az új üzenet létrehozásakor kerül elküldésre. Ha a már létező üzenetnél ezeket szeretnéd megváltoztatni, töröld a státuszüzenetet, majd indítsd újra a resource-t vagy várd meg a következő frissítést. A többi embedbeállítás a következő szerkesztéskor frissül.

## 8. Parancsok és fejlesztői interfészek

```lua
Config.Commands = { Preview = 'discordstatus', Status = 'szerver', Notify = true }
```

| Parancs | Funkció |
| --- | --- |
| `/discordstatus` | Helyi Presence előnézet F8 konzolban |
| `/szerver` | Szerverlétszám és szabad hely; konzol és opcionális GTA értesítés |

Üres parancsnévvel az adott parancs letiltható; `Notify = false` csak a GTA értesítést tiltja. A szerverkonzolon a státuszparancs perjel nélkül használható.

Más resource-ból olvasható replikált állapotok:

```lua
local online = GlobalState.discordLiveOnline
local slots = GlobalState.discordLiveSlots
local name = GlobalState.discordLiveName
```

Az értékek indulás előtt `nil` lehetnek. Nincsenek nyilvános exportok, importok vagy framework callbackek. Belső eventek: `esx_discord_live:telemetry` (kliens → szerver; `activity`, `zone`, `fps`) és `esx_discord_live:server_status` (szerver → kliens; `name`, `online`, `slots`, `free`). Ezek nem nyilvános API-k, ne küldj mesterséges telemetriát.

## 9. Fájlstruktúra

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

## 10. Hibakeresés, frissítés, tesztelés

| Hiba | Ellenőrzés |
| --- | --- |
| Nincs Presence | Application ID, Discord asztali kliens, aktivitásmegosztás, `PresenceEnabled` |
| Nincs kép | Megfelelő alkalmazás és asset kulcs, Discord feldolgozási idő |
| Nincs job | Framework indítási sorrend, `Framework`, `ShowJob`, betöltött karakter |
| Nincs webhook | `Enabled`, URL/convar, csatorna-jogosultság, HTTP kód |
| Nincs aktivitás vagy FPS | Telemetria kapcsolók és frissítési idő; legalább egy jelentés |
| Két státuszüzenet | Régi v6 üzenet, webhookcsere vagy elveszett KVP |
| Nem vált nyelvet | `Config.Locale`, külön `WebhookConfig.Locale`, resource restart |

A módosítások után `restart esx_discord_live`. Mentéskor az egyedi configot, locale fájlokat és szerveroldali webhook-beállítást őrizd meg. A manifest ezeket és a README-ket kizárja az Asset Escrow listából; tényleges védelem a CFX Portalon történik.

A leírás az átvizsgált v7.0.0 egyembedes forrásváltozatra vonatkozik. A saját szervereden ellenőrizd a tényleges Rich Presence és webhook működését. A dokumentáció nem módosítja a resource-t.

## 11. Teljes `config.lua` minta

Az alábbi egy biztonságos, másolható példa. Töltsd ki a saját azonosítódat és a szükséges linkeket; üres Application ID esetén a Presence nem indul el, de a webhook ettől függetlenül használható. A személyes tesztbeállítások nem szerepelnek a dokumentációban.

```lua
Config = {}
Config.Locale = 'hu'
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

## 12. Teljes `server/webhook_config.lua` minta

Az alábbi példában a webhook biztonsági okból kikapcsolt. A saját webhook létrehozása után állítsd az `Enabled` értékét `true`-ra, add meg az URL-t a fájlban vagy a szerveroldali `set` convarban, és töltsd ki a kívánt megjelenési mezőket. Az üres cím a szervernevet, az üres leírás, küldőnév és lábléc a locale alapértelmezéseit használja.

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

## 13. Első tesztelés és kiadás előtti ellenőrzés

1. Ellenőrizd a resource mappanevét és az indítási sorrendet. A `sv_maxclients` értékét a szerver.cfg-ben állítsd be a saját szervered kapacitásának megfelelően.
2. Add meg a saját Application ID-t és az assetek pontos nevét. A webhookhoz külön hozd létre a webhookot és a privát URL-t.
3. Indítsd el vagy indítsd újra a resource-t:

```cfg
refresh
ensure esx_discord_live
```

Módosítás után:

```cfg
restart esx_discord_live
```

4. Lépj be a szerverre. F8-ban a `/discordstatus` chatparancs által kiírt előnézetet ellenőrizd, illetve próbáld ki a `/szerver` parancsot.
5. Ellenőrizd a Discord-profil képeit, feliratait és gombjait. Sétálj, vezess és válts területet; várj meg egy Presence-frissítést.
6. Ellenőrizd a webhookot: a játékoslétszám szerveroldali, az aktivitási minták csak a kliens első érvényes jelentése után jelennek meg. A kliens első jelentési kísérlete nagyjából 6 másodperccel az indulása után történik, majd a konfigurált intervallummal ismétlődik. A Discord-üzenet a következő webhook-frissítéskor mutatja az adatokat.
7. Győződj meg róla, hogy ugyanaz az egyetlen embed frissül, nem jönnek létre új üzenetek. Próbáld ki a Csatlakozás és Weboldal gombot, valamint a magyar/angol nyelvet.

### Gyakori hibák – részletesen

| Jelenség | Teendő |
| --- | --- |
| `Nincs adat` / 0 aktív minta | Ellenőrizd a kliens F8 hibáit, `EnableAggregateTelemetry`, `Telemetry` és `TelemetryIntervalMs` értékeit. Várd meg a következő kliensjelentést és webhook-frissítést. |
| A maximális játékosszám eltér | A script a szerver `sv_maxclients` convarját olvassa; nem az Application ID vagy webhook beállítás szabja meg. |
| HTTP 400 | Ellenőrizd a kép- és link-URL-eket; gombhiba esetén a script feliratos linkekre vált. Ha az újrapróbálkozás is hibázik, javítsd a beállítást és indítsd újra. |
| HTTP 401 / 403 | Ellenőrizd, hogy a webhook nem lett törölve, a token érvényes és a csatorna elérhető. Újraindítás szükséges. |
| HTTP 429 | Ne csökkentsd a frissítési időt. A script kivárja a Discord által közölt késleltetést. |
| HTTP 404 | Törölt státuszüzenetnél (10008) új üzenetet hoz létre; törölt webhook esetén új URL szükséges. |
| `GetResourceKvp` nil hiba | Használd a javított v7 egyembedes változatot, amely `GetResourceKvpString`-et használ az üzenetazonosító olvasására. |
| Nem látszik a weboldalgomb | `ShowWebsite`, `WebsiteUrl`, HTTPS URL és `LinkButtons`; az esetleges feliratos fallback a panelben jelenik meg. |
| Szövegek összeérnek vagy eltér a szélesség | A végleges változat egy embeden belüli teljes szélességű mezőket használ; a Discord kliens és a kijelző mérete továbbra is befolyásolja a tördelést. |
| Nem frissül a webhook profilképe vagy neve | Ezek csak új üzenet létrehozásakor kerülnek elküldésre; lásd 7.5. |
| Offline állapot nem jelenik meg | Ez a resource nem külső uptime monitor; leállás után az utolsó sikeres üzenet maradhat. |

> [!WARNING]
> Nyilvános GitHub-, Tebex- vagy CFX-kiadás előtt a tényleges resource konfigurációiban is cseréld le a saját webhook URL-t és személyes tesztadatokat. Ha egy webhook URL nyilvánosságra került, a Discordon cseréld le. A README-k csak példaértékeket tartalmaznak. A forrásfájlokat ez a dokumentáció nem módosítja.

<!-- blacksector:rich-format-v1 -->
