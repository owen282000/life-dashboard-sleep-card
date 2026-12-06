<p align="center">
  <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/readme-icon.png" alt="Life Dashboard icon" width="128" height="128">
</p>

<h1 align="center">Life Dashboard Sleep Card</h1>

<p align="center">
  <b>One night of sleep as a hypnogram on your Home Assistant dashboard.</b><br>
  Each stage in its own lane along the night's clock, with time asleep and each stage's duration and share.
</p>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/hacs_repository/?owner=owen282000&repository=life-dashboard-sleep-card&category=plugin"><img src="https://img.shields.io/badge/Marketplace-Listed-41BDF5" alt="Listed in the Home Assistant Marketplace"></a>
  <a href="https://github.com/owen282000/life-dashboard-sleep-card/releases/latest"><img src="https://img.shields.io/github/v/release/owen282000/life-dashboard-sleep-card?label=Release&color=30b77e" alt="Latest release"></a>
  <a href="https://www.home-assistant.io/"><img src="https://img.shields.io/badge/Home%20Assistant-2026.3%2B-41BDF5" alt="Home Assistant 2026.3 or newer"></a>
  <a href="https://github.com/owen282000/life-dashboard-sleep-card/blob/main/LICENSE"><img src="https://img.shields.io/badge/License-MIT-blue" alt="MIT license"></a>
</p>

<p align="center">
  <a href="https://github.com/owen282000/life-dashboard-sleep-card#install"><b>Install</b></a>
  &nbsp;·&nbsp;
  <a href="https://github.com/owen282000/life-dashboard-sleep-card#configure">Configure</a>
  &nbsp;·&nbsp;
  <a href="https://github.com/owen282000/life-dashboard-sleep-card#already-use-the-home-assistant-companion-app">Without&nbsp;Life&nbsp;Dashboard</a>
  &nbsp;·&nbsp;
  <a href="https://owen282000.com/life-dashboard/">Website</a>
</p>

<!-- life-dashboard:nav -->
<p align="center">
  <sub>Life Dashboard: <a href="https://github.com/owen282000/life-dashboard-companion-app">Android app</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-companion-app-ios">iPhone app</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-ha">Home Assistant integration</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-stack">Grafana stack</a> &nbsp;·&nbsp; <b>Sleep card</b> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-screen-time-card">Screen time cards</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-year-card">Year card</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-activity-card">Activity card</a> &nbsp;·&nbsp; <a href="https://github.com/owen282000/life-dashboard-before-bed-card">Before bed card</a></sub>
</p>
<!-- /life-dashboard:nav -->

<p align="center">
  <picture>
    <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/readme-hero-phone.png">
    <img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/readme-hero.png" alt="The Sleep card: time asleep, the night's date and times, and lanes for awake, REM, light and deep with the stages as blocks along an hour axis" width="900">
  </picture>
  <br><sub>Sample data. Each stage's duration and share sits next to its lane, or below the chart at phone width.</sub>
</p>

The card reads one sensor and draws what was in it: awake at the top, deep at the bottom, the night running left to right.

With the Life Dashboard app the card fills itself: last night's stages from Health Connect or Apple Health, on Android and on iPhone, and every night kept on its own date in Home Assistant's long-term statistics. The app is listed on Google Play and the App Store as Health Data for Home Assistant.

<a href="https://play.google.com/store/apps/details?id=com.owen282000.lifedashboard&referrer=utm_source%3Dgh-card-readme%26utm_medium%3Dreadme"><img src="https://play.google.com/intl/en_us/badges/static/images/badges/en_badge_web_generic.png" alt="Get it on Google Play" height="60" align="middle"></a> <a href="https://apps.apple.com/app/apple-store/id6824075761?pt=128699800&ct=gh-card-readme&mt=8"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/badges/app-store.png" alt="Download on the App Store" height="40" align="middle"></a>

The card needs a sensor with sleep stages. With the Life Dashboard app that sensor comes from the [Life Dashboard integration](https://github.com/owen282000/life-dashboard-ha), 1.1.0 or newer. The card also works without Life Dashboard: on Android it reads the sleep sensor of [Home Assistant's Companion app](#already-use-the-home-assistant-companion-app).

Prefer a different look, or have a sensor with real state history, such as a sleep tracking app that reports live? Lavve's [Hypnogram card](https://github.com/Lavve/lovelace-hypnogram-card) handles both, and from version 0.1.9 it reads the same `stages` list with `stages_attribute: stages`.

## What you get

- **The shape of the night.** One lane per stage, with connectors between them, so the cycles show at a glance. A short blip stays visible, also on a night with 60 stages at phone width.
- **The numbers beside it.** Time asleep, the night's start and end, and each stage's duration and share of the night.
- **Every segment on demand.** Hover or tap a block for its stage, start, end and duration. On a keyboard, focus the plot and use the arrow keys, Home and End. Screen readers get a text table of the whole night.
- **Your locale and theme.** Hour ticks in your language and time format, the card's colors as CSS variables, and a layout that fits the sections view on a phone.
- **Honest about what's missing.** A night that only reports sleep draws an asleep lane and says so, and a sensor without stages shows an empty state instead of a broken chart.

## How it works

The card runs in your browser and reads two shapes of sensor, with nothing to configure:

- **Life Dashboard**: a sensor such as `sensor.your_phone_last_sleep_asleep`, with a `stages` attribute: a list of `{"stage": "...", "start": "<ISO 8601>", "end": "<ISO 8601>"}`.
- **Home Assistant's Companion app for Android**: `sensor.your_phone_health_connect_sleep_duration`, with the parallel lists `stageTypes`, `stageStartTimes` and `stageEndTimes`.

Stage values are `awake`, `light`, `deep`, `rem`, `sleeping`, `out_of_bed` and `unknown`, plus `awake_in_bed` from Home Assistant's Companion app, which counts as awake. Other names are drawn as neutral, and entries that cannot be read are skipped.

## Install

### Through the Home Assistant Marketplace

In **Settings > Marketplace** (HACS before Home Assistant 2026.11), search for **Life Dashboard Sleep Card** and download it. The button opens it in your Home Assistant straight away:

[![Open your Home Assistant instance and open this repository in the Marketplace](https://my.home-assistant.io/badges/hacs_repository.svg)](https://my.home-assistant.io/redirect/hacs_repository/?owner=owen282000&repository=life-dashboard-sleep-card&category=plugin)

On storage mode dashboards the resource is registered for you. If your dashboards are in YAML mode, add it yourself:

```yaml
lovelace:
  resources:
    - url: /hacsfiles/life-dashboard-sleep-card/life-dashboard-sleep-card.js
      type: module
```

### By hand

Copy `dist/life-dashboard-sleep-card.js` into the `www` folder of your Home Assistant configuration and add it as a resource of the type JavaScript module with the URL `/local/life-dashboard-sleep-card.js`.

### Is it working?

After downloading, refresh your browser. Until you do, the dashboard shows "Custom element doesn't exist: life-dashboard-sleep-card".

With Life Dashboard, `sensor.your_phone_last_sleep_asleep` only appears once the phone has synced a first night with sleep stages. So on day one the card picker can be empty: the sensor shows up after the first night your watch or sleep app has tracked.

## Configure

Add the card from the card picker, which offers the sensors that carry a night, or in YAML:

```yaml
type: custom:life-dashboard-sleep-card
entity: sensor.your_phone_last_sleep_asleep
title: Last night
```

| Option | Required | Description |
| --- | --- | --- |
| `type` | yes | `custom:life-dashboard-sleep-card` |
| `entity` | yes | A sensor with sleep stages, in either shape above |
| `title` | no | Text above the time asleep |
| `score_entity` | no | A sensor with a sleep score from 0 to 100, shown as a ring next to the time asleep |
| `score_thresholds` | no | Where the middle and the high color start, `[60, 80]` by default. `[]` for a ring without color |

Language, time format and time zone follow your Home Assistant profile.

### Sleep score

The card doesn't rate a night itself. If you have a score of your own, such as a template sensor or the score of a ring or a sleep mat, set `score_entity` and the card draws a ring that fills with the score, with the whole number inside it. When that sensor has a `label` or `quality` attribute with text, the card shows that wording under the time asleep. A sensor that is unavailable or has no number shows nothing.

```yaml
type: custom:life-dashboard-sleep-card
entity: sensor.your_phone_last_sleep_asleep
score_entity: sensor.your_sleep_score
score_thresholds: [60, 80]
```

The ring takes its color from the band the score is in: below 60 low, 60 to 79 middle, 80 and up high. `score_thresholds` moves those two borders and takes two rising numbers from 0 to 100; anything else falls back to the default. With `score_thresholds: []` the ring has no band color. The visual editor has the same: once a score sensor is picked, a switch for the color and the two borders.

## Already use the Home Assistant Companion app?

Then on Android you don't need Life Dashboard for this card. It works on its own with Home Assistant's Companion app, which needs:

- **The Android Companion app 2026.11.1 or newer**, the version that added the stages.
- **The Sleep duration sensor switched on**, under Settings, Companion app, Manage sensors, with Health Connect access for sleep. The stages only come with that sensor, not with the separate per-stage duration sensors.

The sensor's state is in minutes and the card doesn't use it: time asleep comes from the stages. Life Dashboard adds the history around the night: every day in long-term statistics, and both phones.

Home Assistant's Companion app for iOS has no timeline of stages, so the card cannot draw a night from it. On an iPhone, use the Life Dashboard app and integration.

## Colors

The colors are CSS variables, so a theme can set them. The score colors follow your theme's error, warning and success colors unless you set them.

| Variable | Default |
| --- | --- |
| `--life-dashboard-sleep-awake` | `#bd8316` |
| `--life-dashboard-sleep-rem` | `#df566f` |
| `--life-dashboard-sleep-light` | `#3d97e8` |
| `--life-dashboard-sleep-deep` | `#5157cf` |
| `--life-dashboard-sleep-neutral` | `#8b94a8` |
| `--life-dashboard-sleep-score-low` | `--error-color`, or `#db4437` |
| `--life-dashboard-sleep-score-mid` | `--warning-color`, or `#ffa600` |
| `--life-dashboard-sleep-score-high` | `--success-color`, or `#43a047` |
| `--life-dashboard-sleep-score` | The text color, for a ring without bands |

## Part of Life Dashboard

This card sits on top of Life Dashboard's other parts, and you only install the ones you need. Put the app on each phone, then pick where the data goes. Both apps send the same payload, so an Android phone and an iPhone can share one Home Assistant, one stack or one server of your own. More at [owen282000.com/life-dashboard](https://owen282000.com/life-dashboard/).

<p align="center">
  <b>On your phone</b><br>
  <a href="https://github.com/owen282000/life-dashboard-companion-app"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/android-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/android-dark.png" alt="Android app: Health Connect and screen time, on Google Play and F-Droid" width="150"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-companion-app-ios"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/ios-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/ios-dark.png" alt="iPhone app: Apple Health and your watch, on the App Store" width="150"></picture></a>
</p>

<p align="center">
  <a href="https://github.com/owen282000/life-dashboard-protocol"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/wire-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/wire-dark.png" alt="Life Dashboard Protocol" width="195"></picture></a><br>
  <sub>one open, signed payload, so anything can receive it</sub>
</p>

<p align="center">
  <b>Where the data goes</b><br>
  <a href="https://github.com/owen282000/life-dashboard-ha"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/ha-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/ha-dark.png" alt="Home Assistant: the integration, with sensors and all your history, in the Marketplace (HACS)" width="150"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-stack"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/stack-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/stack-dark.png" alt="Grafana stack: Postgres, dashboards and MCP, with Docker" width="150"></picture></a>
  <a href="https://owen282000.com/life-dashboard/health-connect-webhook/"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/own-server-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/own-server-dark.png" alt="Your own server: any webhook, or MQTT, guide on owen282000.com" width="150"></picture></a>
</p>

<p align="center">
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/bracket-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/bracket-dark.png" alt="" width="560"></picture><br>
  <sub>Cards and add-ons for Home Assistant</sub><br>
  <picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-sleep-here-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-sleep-here-dark.png" alt="Sleep card, you're here: one night, stage by stage" width="160"></picture>
  <a href="https://github.com/owen282000/life-dashboard-screen-time-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-screen-time-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-screen-time-dark.png" alt="Screen time cards: today, the week and the family" width="114"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-year-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-year-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-year-dark.png" alt="Year card: a year of any sensor, one square a day" width="71"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-activity-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-activity-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-activity-dark.png" alt="Activity card: daily goals, the week and your streak" width="89"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-before-bed-card"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-before-bed-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-before-bed-dark.png" alt="Before bed card: your phone in the last hour before sleep" width="109"></picture></a>
  <a href="https://github.com/owen282000/life-dashboard-wake"><picture><source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-wake-light.png"><img src="https://raw.githubusercontent.com/owen282000/life-dashboard-sleep-card/main/docs/family/chip-wake-dark.png" alt="Wake light: your lights as a wake-up light, with its own card" width="105"></picture></a>
</p>

## Privacy

The card only reads the sensor state Home Assistant already gives your browser, and makes no requests of its own. It has no telemetry or analytics, and there's no server of mine in the path.

<!-- life-dashboard:built -->
## How this is built

Life Dashboard is a one-person project, and [Claude Code](https://claude.com/claude-code) writes a large part of the code. I decide what gets built, read every change before it is merged, and test it on my own phones and Home Assistant before a release. Automated checks run on every pull request, and the [AI policy](https://github.com/owen282000/life-dashboard-companion-app/blob/main/AI_POLICY.md) explains what the AI does and what I check.
<!-- /life-dashboard:built -->

## Documentation

- [Changelog](https://github.com/owen282000/life-dashboard-sleep-card/blob/main/CHANGELOG.md)
- [The Health dashboard](https://github.com/owen282000/life-dashboard-ha/blob/main/docs/dashboard.md) of the integration, to put this card on

## Help and contributing

Bugs go to [issues](https://github.com/owen282000/life-dashboard-sleep-card/issues) here. Questions go to the integration's [Discussions](https://github.com/owen282000/life-dashboard-ha/discussions). No GitHub account? Use the [feedback board](https://owen282000.com/life-dashboard/feedback/), which needs no account. Everything on it is public, so leave out health data, logs and webhook URLs.

Pull requests are welcome, see [CONTRIBUTING](https://github.com/owen282000/life-dashboard-sleep-card/blob/main/CONTRIBUTING.md). The card is one JavaScript file with no dependencies and no build step. Security problems go through a [private advisory](https://github.com/owen282000/life-dashboard-sleep-card/security/advisories/new).

## Support the project

Stars, shares and good bug reports all help. If you want to chip in for the evenings that go into it, there's [Ko-fi](https://ko-fi.com/owen282000). The card stays free and open source (MIT) either way.

MIT licensed. See [LICENSE](https://github.com/owen282000/life-dashboard-sleep-card/blob/main/LICENSE).

<!-- life-dashboard:footer -->
<p align="center">
  <sub>Made by <a href="https://github.com/owen282000">Owen Vogelaar</a> for the self-hosting and quantified self crowd.</sub><br>
  <sub>Google Play and the Google Play logo are trademarks of Google LLC.</sub><br>
  <sub>Apple, the Apple logo and App Store are trademarks of Apple Inc.</sub>
</p>
<!-- /life-dashboard:footer -->
