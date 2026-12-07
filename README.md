# HomeControl

Google Home control for project `homecontrol-dde07`. A voice command hits the `smarthome` function, which reads IR codes from Realtime Database `/ir_codes` and publishes them to Pub/Sub topic `ControlCommands`. A Raspberry Pi ([shauera/RaspberryIR](https://github.com/shauera/RaspberryIR)) pulls that topic and transmits IR.

The functions run as the default App Engine service account (`homecontrol-dde07@appspot.gserviceaccount.com`). That account has Editor, so it can publish to `ControlCommands`.

Realtime Database is in `asia-southeast1`. The functions are 1st gen, runtime `nodejs22`, region `us-central1`. Node.js 22 on 1st gen is deprecated on 2027-04-30 and decommissioned on 2027-10-31, so this runtime will need a 2nd gen migration before then. Firestore is not used.

`functions/index.js` may load `./smart-home-key.json`. That key is not in git and is not deployed, so `requestsync` and `reportstate` do not call Home Graph.

Cloud Functions build images in Artifact Registry (`us-central1`) are deleted after 1 day.

## Functions

All six are 1st gen in `us-central1`. HTTPS URLs are `https://us-central1-homecontrol-dde07.cloudfunctions.net/<name>`.

| Function | Role |
| --- | --- |
| `smarthome` | Google Home fulfillment |
| `login` | Fake OAuth login page |
| `fakeauth` | Account-linking authorization URL |
| `faketoken` | Account-linking token URL |
| `requestsync` | Asks Home Graph to resync devices (inactive without the service-account key) |
| `reportstate` | Realtime Database trigger on `{deviceId}` (Home Graph call inactive without the key) |

Account linking is fake OAuth in test mode: client ID `ABC123`, one hardcoded user.

Removed and no longer deployed: `addMessage`, `makeUppercase`, `publishHomeControlCommandEvent`, `uploadCodes`, and the Firestore database.

## Deploy and rollback

Deploy with firebase-tools, one function at a time:

```
firebase deploy --only functions:smarthome
firebase deploy --only functions:login
firebase deploy --only functions:fakeauth
firebase deploy --only functions:faketoken
firebase deploy --only functions:requestsync
firebase deploy --only functions:reportstate
```

Deploying one function leaves the others in place. A full `firebase deploy --only functions` also deletes Cloud Functions that this source no longer exports.

To roll back, check out the previous commit and redeploy.

## Backing up and restoring IR codes

`database/ir_codes.rtdb.json` is an export of `/ir_codes` from Realtime Database instance `homecontrol-dde07-default-rtdb`, taken 2026-12-07.

On EXECUTE, `smarthome` reads `/ir_codes/<deviceId>/code`. The value is a comma-separated string of IR timings. For the lights, `<deviceId>` is the Google Home device id from `functions/devices.json`:

- `1` is all lights on (Bright mode). Device `1` sends this code.
- `2` is all lights off (Dark mode). Device `2` sends this code.
- `3` through `11` are the individual lights, and each device id is used as the key.

Device `20` (Main AC) reads `acMainOn` when `params.on` is true and `acMainOff` otherwise. Device `21` (Bedroom AC) reads `acBedroomOn` or `acBedroomOff` the same way.

Backup:

```
firebase database:get /ir_codes --project homecontrol-dde07 > database/ir_codes.rtdb.json
```

Restore overwrites `/ir_codes` and asks for confirmation:

```
firebase database:set /ir_codes database/ir_codes.rtdb.json --project homecontrol-dde07
```

The Pi's `AllCodesCombined.ircodes` in [shauera/RaspberryIR](https://github.com/shauera/RaspberryIR) holds the same timings as an offline copy. That file uses `allOn` and `allOff` instead of keys `1` and `2`.

## History / original setup notes

### Pub/Sub

Topic `ControlCommands` in project HomeControl.

- Service account `HomeControlCommandPublisher` has Pub/Sub Publisher on that topic. The functions do not use it; they publish as the default appspot service account.
- Service account `HomeControlCommandSubscriber` has Pub/Sub Subscriber on the subscription. Its key is used by the Raspberry Pi.

### Account linking

In the Actions console, smart home action "Home Control", Develop > Account linking:

```
Client ID           : ABC123
Client secret       : DEF456
Authorization URL   : https://us-central1-homecontrol-dde07.cloudfunctions.net/fakeauth
Token URL           : https://us-central1-homecontrol-dde07.cloudfunctions.net/faketoken
```

Fulfillment URL: `https://us-central1-homecontrol-dde07.cloudfunctions.net/smarthome`.

### Home Graph key

Enable the Home Graph API. Service account `HomeControl Home Graph API` needs role Service Account Token Creator. Save its key as `functions/smart-home-key.json` (gitignored) and deploy it with the functions to turn `requestsync` and `reportstate` Home Graph calls back on.
