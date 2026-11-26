# Pool Ants Mayhem - Privacy policy

- **App:** Pool Ants Mayhem (`com.havivstudios.poolants`), on Google Play and the App Store
- **Publisher:** Adi Haviv, publishing as an individual under the name HavivStudios
- **Contact:** havivgamestudios@gmail.com
- **Effective:** with version 0.6.0 of the game (the soft launch build)
- **Version of this document:** 2 (see [Changes](#changes) at the end)

---

## The short version

Pool Ants Mayhem is a single-player arcade game made by one person, me. I have no server and
no account system: your progress is a file on your own phone. The game never asks for your
name, email, contacts, photos or location.

From version 0.6.0 the game carries three things from Google and one from Unity, and each of
them sends some data off your phone:

- **video ads you choose to watch** (Google AdMob), for a reward: a second chance, double coins,
  a fresh draw of the picks, or one more tool charge. An ad never plays unless you tap for it;
- **play statistics and crash reports** (Google's Firebase), so I can see where the game is too
  hard and what breaks. You can turn these off;
- **a consent form** (Google's User Messaging Platform), where the law asks for your choice;
- **a small shop** (Unity In-App Purchasing), which hands each purchase to Google Play or the
  App Store. I never see your card or your payment details.

## What leaves your phone, who receives it, and why

| Kit | What it collects | Why | When |
| --- | --- | --- | --- |
| **Google Mobile Ads** (AdMob) | Your device's advertising identifier (on an iPhone only if you allow tracking), your IP address and the approximate location it gives, the device and app (model, system, language, app version), and how you interact with ads (which were shown, tapped, finished) | To show the ad you asked for, to pay for it, to measure it and to prevent fraud. Ads may be personalised only where you allow it | After the consent step, from launch: the kit starts and keeps one ad ready, so it runs even if you never watch an ad |
| **User Messaging Platform** (Google's consent form) | Your IP address and approximate location (to know which law applies), the device, and the choices you make in the form | To ask for and remember your choices about ads and statistics where the law requires it (the EEA, the UK, Switzerland, some US states) | At launch, and when you open **Settings > Ads and privacy** |
| **Firebase App** | A random installation identifier for the app (not linked to your name or to an advertising identifier) | The shared core that Analytics and Crashlytics need | Only while statistics or crash reports may be sent |
| **Firebase Analytics** | Play events (a stage begun, cleared or lost, a door or ad taken, a gift taken, a pack bought by its product name, a setting changed), session length, the app version, device model, system and language, and the country or region worked out from your IP address. A random app-instance identifier, never the advertising identifier | To see how people play, where the game is too hard, and whether the doors and the shop are fair | Only after the consent step allows it **and** while **Settings > Help improve the game** is on |
| **Firebase Crashlytics** | When the game crashes: what the game was doing (the stack trace), the device model and system, free memory and disk, the app version, and a random installation identifier | To find and fix crashes | Same switch as Analytics: only after consent allows it and while **Help improve the game** is on |
| **Unity IAP** (In-App Purchasing) | Nothing for me. It asks Google Play or the App Store for the packs' prices and hands them your purchase; the game keeps the purchase's transaction number in the save so a pack is granted once | To sell the starter pack and the coin packs | When you open the shop and when you buy |

The game's own code talks to no server: everything that leaves the phone goes through
these kits, over encrypted connections (HTTPS). Unity's own analytics, crash reporting and
hardware statistics are off in the build.

Google acts as my service provider for Firebase. For ads, Google also uses the data for its
own purposes under [Google's privacy policy](https://policies.google.com/privacy) and
[how Google uses information from apps that use its services](https://policies.google.com/technologies/partner-sites).
Purchases are handled by Google Play or Apple under their own privacy policies.

I never sell your data, and I never receive anything that names you.

## Your choices, and where they are in the game

| Choice | Where | What it does |
| --- | --- | --- |
| Watch an ad or not | The film-frame button on a door (after a rescue is used, after a win, at a beat, on home) | An ad plays only after your tap. Ignore the button and nothing happens |
| Statistics and crash reports | **Settings > Help improve the game** (Hebrew: **הגדרות > עזרה בשיפור המשחק**) | Off: nothing is sent to Firebase, at once. The game still keeps its own play log on your phone |
| Personalised ads and data use, where the law asks | The consent form at first launch, and **Settings > Ads and privacy** (**פרסומות ופרטיות**), shown wherever the law gives you that choice | Change your answer at any time. Refusing still lets you play and still offers non-personalised ads |
| Tracking (iPhone) | Apple's question, asked once after stage 4, on home, after a one-line card. Change it later in the iPhone's **Settings > Privacy & Security > Tracking** | "Ask App Not to Track" keeps the advertising identifier from the ads kit; the ads are then not personalised |
| Purchases | The shop's "+" by the coin purse | Nothing is bought without the store's own sheet and your confirmation |

## What is stored on your phone

All of it is in the app's own private folder, which no other app can read and which is deleted
when the game is uninstalled.

| File | What it is |
| --- | --- |
| The save | Your game: the stage you reached, coins, upgrades, your record, the daily run, the gift calendar's step, the packs you bought (their transaction numbers, so each is granted once), and your settings. |
| Play log (`poolants-events.jsonl`) | The same play events Firebase Analytics may receive, kept on the phone so the game can be balanced. Capped at 1 MB. |
| The consent kit's answer | Your consent choices, kept by Google's form on the phone. |

## Permissions (Android)

- **Internet** and **network state**: for the ads, the statistics and the store.
- **Vibration**: for the game's touches. Turn it off under **Settings > Vibration**.
- **Advertising ID** and Android's ad services permissions: added by the ads kit.
- **Billing**: added by the shop, so Google Play can sell the packs.
- **Wake lock, foreground service, start at boot**, and **install referrer**: added by the ads
  and Firebase kits for their background work and to know which store installed the game.

The game asks you for no permission while you play. On an iPhone the one question is Apple's
tracking question above.

## How long data is kept

- Firebase Analytics: two months (the default), and a daily copy kept up to 60 days in a free
  Google BigQuery sandbox (EU region, advertising identifiers never exported), which I use only
  to read the play numbers.
- Firebase Crashlytics: crash reports for 90 days.
- Google's ads: under Google's own policies (links above).
- On your phone: until you uninstall the game or clear its storage.

## Children

Pool Ants Mayhem is made for players aged 13 and over and is not directed at children. Ads are
requested as not child-directed. I do not knowingly collect data from children under 13; if
you believe a child has used the game and you want their data removed, write to me at the
address below.

## Your choices in one list, and deleting your data

- Turn statistics and crash reports off: **Settings > Help improve the game**.
- Change your consent: **Settings > Ads and privacy** (where shown).
- Stop ad tracking on an iPhone: the iPhone's **Settings > Privacy & Security > Tracking**; on
  Android, Android's settings let you delete or reset the advertising ID.
- Delete everything on the phone: uninstall the game, or clear its storage.
- Delete what Firebase holds: write to me at havivgamestudios@gmail.com. Because I hold no
  name or account, tell me roughly when you played and on which phone; I will delete what can be
  found and answer within 30 days. Data not deleted on request is deleted anyway at the end of
  the periods above.

## Changes

If the game starts collecting anything new, this page changes first, with its version below,
and the stores' data forms change with it.

| Version | Date | What changed |
| --- | --- | --- |
| 1 | 2026-11-19 | First version, for the 0.5.0 closed test: the game sent nothing off the phone. |
| 2 | 2026-11-25 | For 0.6.0, the soft launch build: rewarded ads (Google AdMob), the consent form (User Messaging Platform), statistics and crash reports (Firebase Analytics and Crashlytics), the shop (Unity IAP), the iPhone's tracking question; written in the first person, since I publish as an individual. |

## Contact

Questions about this policy, or a request to delete data: havivgamestudios@gmail.com.
