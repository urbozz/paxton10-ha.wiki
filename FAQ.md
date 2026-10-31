# FAQ

## Does it work with Paxton Net2?

No. Paxton10 and Net2 are separate Paxton access control systems, with different software, servers, and APIs. This integration only works with Paxton10.

## Why does each door event appear twice in the logbook?

Each Paxton event produces two separate things in Home Assistant, and the logbook records both:

- The door's event entity changes state. Home Assistant logs every event entity's state change, from any integration. That line reads "detected an event", and it can't include the user.
- The integration fires `paxton10_event` on the event bus. The integration describes it as, for example, "Front Door logged access permitted by *user*".

The integration can't merge or hide either line. To see only the integration's line, exclude the event entities from the logbook in `configuration.yaml`:

```yaml
logbook:
  exclude:
    entities:
      - event.front_door
      - event.car_park_gate
```

List your own door event entities. Avoid `entity_globs: [event.*]` unless you want to hide every event entity, from every integration.

## How do I see who opened a door?

Turn on **Include user names in events** in the integration's options. Then:

- **Logbook**, and each door's **Activity** on its device page, show lines like "Main Entrance Door logged access permitted by *user*".
- For the latest event only, open the door's event entity and expand **Attributes**. `user_name` is the latest user.

For intercom events, `user_name` is the user who was called, for example "Front Door logged call made to Alex Smith".

The recorder keeps user names in history, which is 10 days by default, and anyone with dashboard access can see them. Turn the option off if that's a concern.

## Can I see which credential was used?

Turn on **Include credential names in events**. Access events then carry `credential_name`: the name the credential was given in Paxton, exactly as it was entered. It's on the door's event entity and in `paxton10_event`, and from version 0.7.5 it's also in the **Logbook** line, for example "Front Door logged access permitted by *user* (credential: Keyfob 12)". The credential's number is never passed on.

The integration doesn't report a credential type. Paxton's events don't include one, and the name is free text: Paxton fills it in with the type, such as "Keyfob", but anyone can change it, so a name isn't a reliable type. Versions 0.6.2 to 0.7.2 guessed a `credential` type from the name. 0.7.3 removed it.

## Can I tell whether someone came in or went out?

Yes, for `access_permitted` events. The `reader` attribute says `entry` or `exit`, depending on which reader the credential was used on. It's on the door's event entity and in `paxton10_event`. If Paxton's event doesn't say which reader, `reader` is empty. Exit button presses arrive separately, as `exit_request`.

## How do I install Paxton10?

Paxton10 is in the Home Assistant Marketplace catalogue. In Home Assistant, go to **Settings > Marketplace**, search for **Paxton10**, and select **Install**. On Home Assistant 2026.10, which has no Marketplace, install it from HACS instead. For a manual install, see [Install in the README](https://github.com/urbozz/paxton10-ha#install).

## I installed Paxton10 with HACS. Do I need to change anything?

No. When you update to Home Assistant 2026.11, the Marketplace takes over everything HACS installed, including Paxton10, and keeps updating it. It also removes HACS. That applies whether you added Paxton10 as a custom repository or from the HACS store.

## When does a new release appear?

The Marketplace checks the catalogue for new versions every 6 hours. A new Paxton10 release then appears under **Settings > Updates**, with its release notes.

## Door events stopped, but everything else works

The Paxton account probably lacks the **Reports** permission, which Paxton needs before it shows the event log. Home Assistant logs one warning saying the account can't read the event log, and diagnostics show `event_log_forbidden: true`. Grant the permission in Paxton10, then reload the integration.

## How quickly does a controller problem show?

Only with **Include controllers and entry panels** on, which adds the controller and entry panel devices. It's off for new installs from version 0.7.12.

- A restart or reinstate shows within about a second: Paxton logs a hardware event, and the integration reads the controller list straight away.
- A controller going offline should log a hardware event too, but that hasn't been seen on a live site yet. Failing that, it shows once Paxton's offline device count changes, or at the next controller read, within 10 minutes (30 on Remote).
- A change that logs no event and moves no count, such as a firmware version, can take up to 10 minutes, or 30 minutes on the Remote connection.

## Can I change how often it reads from Paxton?

No. From version 0.7.7 the intervals are fixed, because Home Assistant doesn't let integrations offer polling intervals as options. Events and door states arrive live anyway. The fixed reads are the summary and door states every 30 seconds, the controller list every 10 minutes (30 on Remote) if **Include controllers and entry panels** is on, and the event log every 10 seconds while the live feed is down. Updating removes the old interval options from the integration by itself.

## How much network traffic does it use?

With **Include controllers and entry panels** on, about 8 MB a day for each controller on Direct (3 MB on Remote), plus about 25 MB a day for everything else. With it off, which is the default for new installs from version 0.7.12, only the 25 MB or so: the controller list is never read. On Direct, all of it stays on the local network.

## Why is Active users out of date?

**Active users** is Paxton's own count, and Paxton only recalculates it when a new session starts: when someone signs in to the Paxton10 web app, or when Home Assistant starts or reloads the integration. It resets at midnight UTC, and doesn't go up each time someone uses a credential, so it can be hours behind. Reading it more often doesn't help. Signing in again on a schedule would refresh it, but each sign-in adds an "operator logged on" entry to Paxton's event log, so the integration doesn't. Use door events, not this count, for anything that needs to be timely.

## Are events missed while Home Assistant restarts?

Yes. On start-up, the integration skips events that happened before it was running. It doesn't replay them. Events that happen while Home Assistant is stopped or restarting never reach Home Assistant, but they stay in Paxton's own event log.

## What does an `other` event mean?

Paxton sent an event type the integration doesn't know yet. See [[Event types]] for the known numbers, and for how to help identify a new one.

## Can each user have a Home Assistant that sees only their own activity?

Yes. Give each user a Paxton account whose software permission has Events on a group containing only them, plus Read on Reports and on the doors, and Events on the doors they use. Paxton then shows that account only that person's door events, in the event log and on the live feed. The doors' lock state stays visible, without saying who. See [A login that sees only one person's activity in the README](https://github.com/urbozz/paxton10-ha#a-login-that-sees-only-one-persons-activity).

From version 0.7.11, you can move an existing installation to that person's account with **Reconfigure**, without deleting the integration. Leave **Include controllers and entry panels** off for these logins: it saves about 80% of the traffic, which matters if each person's Home Assistant connects through Remote.

## Can I open doors from Home Assistant?

Yes, if you turn on **Allow door control**, either in setup or in the integration's options. Each door then gets an **Open** button. It releases the door for its door open time, the same as opening it from the Paxton10 software, and Paxton logs it as opened by software. It's off by default, and the client blocks every other write to the server.

The Paxton account needs building permission to each door it opens. See [Paxton account permissions in the README](https://github.com/urbozz/paxton10-ha#paxton-account-permissions).

## Why is there an Open button, not a lock?

Home Assistant's lock entity expects commands to unlock a door and keep it unlocked, and to lock it. Paxton10 has neither from software. Its software open is a timed release, and a door stays unlocked only through Paxton10's own configuration: toggle operating mode, a time profile, triggers and actions, or a fire alarm. So the integration has an **Open** button for the release, and a **Lock** sensor that shows the door's real state, whatever unlocked it. See the [[Glossary]].

## Open fails: the door didn't unlock within 5 seconds

Paxton10 accepts a request to open a door even when it won't carry it out. It doesn't open a door from software while an intruder alarm covering it is armed, or while the door is in lockdown, unless the account is exempt from the lockdown. The integration waits up to 5 seconds for the door to unlock, as the Paxton10 web app does, and fails the press if it doesn't.

Check the intruder alarm, whether a lockdown is active, and whether the door is online in Paxton10. Also check that the account has building permission to the door.
