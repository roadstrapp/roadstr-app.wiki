# Journey and achievements

**Journey** keeps private travel statistics and unlocks achievements as your validated distance grows. It is **off by default**,
and so is its optional encrypted sync — two separate switches.

## Turning it on

*Settings → Roadstr Journey & rewards → Enable Journey and rewards.* Roadstr then counts validated distance **only while a
Roadstr navigation is active**. Open the **Journey dashboard** from the same card.

## What counts

Roadstr counts only distance it can defend. Each mode of transport has its own physical limits, and these are left out:

- fixes with poor accuracy;
- jumps the chosen mode of transport could not make ("teleports");
- gaps in the GPS signal;
- standing still;
- duplicate or out-of-order fixes.

Estimated (dead-reckoned) map positions never count. Distance from GPS is *client evidence*, not proof, and the app does not
claim otherwise.

## The dashboard

Trips, totals for **this month** and **this year**, distance **by mode of transport**, your **last session**, and how many of the
17 achievements you have. Everything stays on the phone.

## The 17 achievements

Each is a gold reward coin. Locked rewards stay muted; tap one for its details; unlocked coins rotate in 3D with animated
highlights. They unlock from total validated distance:

| # | Achievement | Distance | | # | Achievement | Distance |
|---|---|---|---|---|---|---|
| 1 | Ignition | 1 km | | 10 | Borderless | 2,000 km |
| 2 | Street Rookie | 5 km | | 11 | Road Warrior | 4,000 km |
| 3 | Detour Hunter | 15 km | | 12 | Atlas Runner | 8,000 km |
| 4 | Wanderlust | 30 km | | 13 | Continental Drifter | 16,000 km |
| 5 | Wayfinder | 60 km | | 14 | Planet Roamer | 32,000 km |
| 6 | Road Rebel | 120 km | | 15 | Earthshaker | 60,000 km |
| 7 | Asphalt Nomad | 250 km | | 16 | Roadstr Myth | 100,000 km |
| 8 | Horizon Chaser | 500 km | | 17 | The Impossible Road | 1,000,000 km |
| 9 | Long Hauler | 1,000 km | | | | |

## Journey sync (optional, separate)

*Sync Journey with Nostr* stores your history as **encrypted NIP-78 events** (kind 30078) so it follows you across devices.

- Content is encrypted with **NIP-44 to your own key** before it is signed. Public tags carry only the format name and hashed
  device addressing — never routes, coordinates, start/end addresses or trip facts.
- Each device owns its own chunks, and a signed, encrypted **manifest** lists the exact chunk hashes. So one phone cannot
  overwrite another's history, and a partial answer from a relay is never mistaken for a complete one.
- Sessions from different devices stay distinct; if their times overlap, Roadstr flags them for review rather than claiming it
  can prove two GPS records are the same trip.
- If your signer cannot do NIP-44, sync **stops and keeps the local data**. There is no cleartext fallback.

What NIP-44 does *not* hide: your public key, the event time, your IP address, the app namespace and the approximate size of
the ciphertext. And because relays replicate, **deleting your local history cannot delete what relays already hold** — the
screen says so when you clear it.

## Badges on your Nostr profile (NIP-58)

Roadstr contains a strict **NIP-58 client**: it can read badge definitions (kind 30009), awards (kind 8), profile badges
(kind 10008) and badge sets (kind 30008), and it preserves badges from other projects when it adds one.

**Roadstr does not issue official badges.** No issuer key or badge image host exists in the app, and the client will not invent
definitions or asset URLs. So the *Show on Nostr profile* control stays unavailable, and your local achievements work either
way. A build that sets an issuer can offer it; the flow is then verify the issuer's definition, verify a matching award for your
account, ask your signer to update kind 10008 — and only after you choose it. See
[docs/journey-nostr.md](https://github.com/roadstrapp/roadstr-app/blob/main/docs/journey-nostr.md).
