# FreeDi Macro Updates

This repository holds the official Klipper macros of FreeDi, one folder per printer model.
The FreeDi Macro Updater on your printer reads it and shows you which macros have a new version.
You decide which ones to take over. Macros you changed yourself are recognised and kept unless
you choose otherwise.

## Layout

- `freedi/<printer_model>/manifest.json` lists every macro with its version, checksum and the
  checksums of all earlier official versions.
- `freedi/<printer_model>/<NAME>.macro` is the macro section exactly as it stands in `macros.cfg`.

Printer models: `x-max3`, `x-plus3`, `x-smart3`, `q1_pro`, `plus4`.

## How it is maintained

The files are generated from the macros that ship with FreeDi. Please don't edit them by hand.
A changed macro always gets a new version, and its old checksum stays in the manifest so the
updater can tell an official version from your own edit.

Found a problem with a macro? Open an issue at https://github.com/Phil1988/FreeDi and we'll
look at it together.

## Credits

The updater and the macro manager were written by Jürgen
([Shadowrom2020](https://github.com/Shadowrom2020)).

## License

[PolyForm Shield 1.0.0](LICENSE.md), like the open parts of FreeDi.
