# Recent Changes: 2.1.1 → 2.1.2

Only what changed since the previous version. Older versions are in the [changelog](https://github.com/Cold-Development/MoneyPouchDeluxe/releases).

## 🔊 Sounds for each pouch

Every pouch can now have its own sounds, under `options.sound` in `pouches.yml`. The sounds you leave out use the ones from `config.yml`, so existing pouches sound exactly as before.

```yaml
tier3:
  options:
    economytype: "VAULT"
    sound:
      open: "block.ender_chest.open"      # when the pouch is right-clicked
      reveal:                             # at every revealed digit
        sound: "block.note_block.bell"
        pitch: 1.2
      end: "ui.toast.challenge_complete"  # when the prize is paid
```

- `""` mutes one sound for that pouch only.
- Full guide: [Pouch Configuration → `options.sound`](Configuration-for-Pouches#optionssound).

## 🎚️ Volume and pitch

Every sound, in `config.yml` and per pouch, can now have a volume and a pitch. Write the sound as a section instead of a name:

```yaml
    endsound:
      sound: "ENTITY_PLAYER_LEVELUP"
      volume: 1.0
      pitch: 1.5
```

Both are optional. Without them, sounds play at volume `3` and pitch `1`, as before. See [Main Configuration → Sounds](Configuration#sounds).

## 📦 New default pouches

New installs get a ready-to-use `pouches.yml`: money pouches `tier0` – `tier11`, lucky tickets `luckyticket1` – `luckyticket4`, a `pointsbag` and an `xppouch`, each with its own sounds. See [The example pouches](Installation#the-example-pouches).

## 🐛 Fixes

- **`sound.enabled: false` now works.** It used to be ignored. It now turns off every sound, the ones set per pouch included.
- **The reveal sound no longer plays before the first digit.** The title's first frame, where the whole number is still hidden, is now silent; the sound starts with the first digit.

## 🧩 For developers

- `Pouch#getOpenSound()`, `getRevealSound()` and `getEndSound()`: the pouch's own sound, or `null` when it uses the one from `config.yml`.
- New class `dev.padrewin.moneypouchdeluxe.api.PouchSound`.

See [Developer API → Pouch sounds](Developer-API#pouch-sounds).

## ⬆️ Updating from 2.1.1

1. Replace the jar and restart the server (`/mp reload` doesn't load a new jar).
2. Nothing else is required: `config.yml`, `pouches.yml` and your messages are kept as they are.

Good to know:
- **If you had `sound.enabled: false`**, your sounds will now actually be off. Set it to `true` to hear them again.
- **Your `pouches.yml` doesn't change.** To see the new default pouches, rename your file (for example to `pouches-old.yml`) and restart: a new one is generated. Copy the pouches you want into your own file, then put your file back.
