# Glossary

Paxton10 uses its own names for things. This page explains the ones the integration's documentation uses, and what each means in Home Assistant.

| Paxton10 term | What it means | In Home Assistant |
|---|---|---|
| Access point | A door, gate, or barrier with a lock that Paxton10 controls. | One door device, with an **Event** entity, a **Lock** sensor and, with **Allow door control** on, an **Open** button. |
| Timed operating mode | A valid credential unlocks the door for its door open time, then it relocks. | The **Lock** sensor turns on for the door open time. |
| Toggle operating mode | A valid credential unlocks the door, and it stays unlocked until a valid credential is presented again. | The **Lock** sensor stays on until the door is locked again. Events: `toggled_open` and `toggled_closed`. |
| Door open time | How long a timed release keeps the door unlocked. Set per door. | The **Open** button uses it. Home Assistant can't change it. |
| Time profile | A schedule. A door can stay unlocked during one, for example during working hours. | The **Lock** sensor stays on while it applies. Events: `unlocked` and `relocked`. |
| Control device (open) | Opening a door from the Paxton10 software. It's a timed release, checked against the account's building permissions. | The **Open** button sends the same request. |
| Triggers and actions | Paxton10's own automation rules, for example "close door" or "toggle door". | Not controlled from Home Assistant. Their effect shows in the **Lock** sensor. |
| Lockdown | A rule that locks a set of doors until a permitted user deactivates it. Exempt users can still open them. | Doors in lockdown show as locked. **Open** fails unless the account is exempt. Lockdown events arrive as `other`. |
| Intruder alarm | Paxton10's alarm integration. While it's armed, the doors it covers don't unlock on time profiles, and can't be opened from software. | **Open** fails on those doors. |
| Fire alarm | An input that unlocks the doors listed on it, unless an armed intruder alarm also covers them. | The **Lock** sensor turns on. |
| Door contact | A sensor that tells the controller whether the door is physically open. Needed for forced and left open alarms. | Needed for the **Forced or left open** sensor and the `forced` and `left_open` events. |
| Building permissions | Which doors a user can open, with a credential or from the software. | The Home Assistant account needs building permission to each door its **Open** buttons release. |
| Software permissions | What a user can see and change in the Paxton10 software, set per group as Full, Read, or Events. The **Reports** permission covers the event log. | See [Paxton account permissions in the README](https://github.com/urbozz/paxton10-ha#paxton-account-permissions). |
| Operator | Someone signed in to the Paxton10 software, including the Home Assistant account. | Sign-ins and sign-outs arrive as `operator_logged_on`, `operator_logged_off`, and `operator_logged_on_remotely` events. |
| Remote access | Paxton's relay, which lets the software reach the server over the internet. | The **Remote** connection. Use it when Home Assistant can't reach the server directly, or as the fallback route: every request goes through Paxton's relay. |

Sources: Paxton's application notes AN0004 (operating modes), APN-0009 (time profiles), APN-0021 (triggers and actions), APN-0032 (intruder alarm), APN-0033 (fire alarm), APN-0063 (lockdown), and APN-0007 and APN-0017 (permissions), on [paxton-access.com](https://www.paxton-access.com).
