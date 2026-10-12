# Event types

Every entry in the Paxton10 event log has a numeric type, which Paxton calls `EventTypeId`. The integration translates the numbers it knows into names. It fires any other number as `other`, with the number in `event_type_id`.

For what each type means, see [Event types in the README](https://github.com/urbozz/paxton10-ha#event-types). This page tracks where each number came from, and which ones still need confirming on a live site.

## Status

| `event_type_id` | `event_type` | Source | Seen live |
|---|---|---|---|
| 1 | `unknown_credential` | Web app code | Yes, on 4.11 |
| 2 | `lost_credential` | Web app code | No |
| 3 | `access_not_made` | Web app code | No |
| 4 | `no_permission` | Web app code | No |
| 5 | `access_permitted` | Web app code | Yes, on 4.11 |
| 6 | `exit_request` | Web app code | Yes, on 4.11 |
| 7 | `opened_by_software` | Web app code | Yes, on 4.11 |
| 8 | `unlocked` | Web app code | No |
| 9 | `relocked` | Web app code | No |
| 10 | `left_open` | Web app code | No |
| 11 | `closed` | Web app code | No |
| 16 | `forced` | Web app code | No |
| 17 | `toggled_open` | Web app code | No |
| 18 | `toggled_closed` | Web app code | No |
| 140 | `intercom_unlocked` | Live event log | Yes, on 4.11 |
| 141 | `intercom_not_unlocked` | Live event log | Yes, on 4.11 |
| 142 | `call_not_answered` | Live event log | Yes, on 4.11 |
| 145 | `call_made` | Live event log | Yes, on 4.11 |
| 700 | `operator_logged_on` | Web app code | Yes, on 4.11 |
| 701 | `operator_logged_off` | Web app code | Yes, on 4.11 |
| 708 | `operator_logged_on_remotely` | Web app code | No |

"Web app code" means the number comes from the Paxton10 4.11 web app's own list of event types. "Live event log" means the number was matched to an entry in a site's Paxton event log. The intercom types aren't in the web app's list, so live data is their only source.

## Not yet numbered

| Paxton's name | Notes |
|---|---|
| Lockdown activated or deactivated, a door entering or leaving lockdown, an exempt user granted or a non-exempt user denied | Paxton logs these during a lockdown. Not mapped: they arrive as `other`. |

Types 702 to 707 are numbered in the web app's list, but not mapped: they record configuration changes, such as an item being added, modified, or deleted in the Paxton10 software. They arrive as `other`, with no door entity.

## Sign-in events

Types 700, 701, and 708 are sign-ins to and sign-outs from the Paxton10 software, mapped from version 0.7.9. They aren't about a door, so they fire `paxton10_event` with no door entity, and appear in **Logbook** as, for example, "Paxton10 logged a sign-in by Alex Smith". The integration's own sign-in appears too, each time it renews its sign-in token, about every 12 hours. Its sign-in at start-up doesn't, because it happens before the integration starts listening, and events from before then are never replayed.

## Hardware events

Some types are about controllers and panels rather than door access. They arrive as `other`. With **Include controllers and entry panels** on, the integration reads the controller list straight away when one arrives, so status, battery, and power supply update early. The numbers come from the web app's list: 12 to 15, 19 to 22, 50 to 52, and 300 to 306.

Only type 12 has been seen live, on 4.11. Paxton logs it for each door when a controller restarts or is reinstated. If you see another of these numbers live, report it as below.

## Help identify a number

If an event arrives as `other`:

1. Note its `event_type_id` and `time`. To find them, go to **Developer tools > States**, and look at the door's `event.` entity. Alternatively, find the line in **Logbook**: it reads "logged Paxton event type *N*".
2. In the Paxton10 web app, open the event log, and find the entry at that time on the same door.
3. Open an [issue](https://github.com/urbozz/paxton10-ha/issues) with the number, Paxton's event name, and your Paxton10 version. Leave out user names.

The same steps confirm a "No" in the table: if you see one of those types live, report it, so the page can be updated.
