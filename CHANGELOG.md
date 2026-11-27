# Changelog

## 1.1.3

- Updated for game version 1.21. This mod's copy of `pam_sort_guests_into_ecumenical_council_groups_effect`, which sorts the AI attendees into Innovators and Conservatives before each debate, was still the one from 1.20, so with the mod loaded councils kept the old sorting. It is now the 1.21 version: AI attendees join the Innovators only if their support for the current proposal passes the game's threshold, only those who lean towards the change are flipped to the Innovators, and if no AI attendee supports the host, the least opposed Conservative (never the Head of Faith) is moved to the Innovators. The mod's changes are the same: an AI Head of Faith who is not the host is never an Innovator and is never flipped.
- The other effects and the vote tally event this mod overrides did not change in 1.21.

## 1.1.2

- Fixed a vanilla bug in this mod's copy of `ecumenical_council_become_innovator_effect`, which also undid the Unofficial Patch fix for it when both mods were loaded: with the option "Let the light win over the assembly." of the Ecumenical Council event "In the Light", the up to three Conservatives it promises could fail to join the Innovators, because the change was applied to the council instead of to each of them. The mod now includes the Unofficial Patch fix, whether or not the Unofficial Patch is loaded. Nothing else changes.

## 1.1.1

- Not compatible with Protected Rites 1.1.0 or later, which overrides the same vote tally event. The game now tells you once per game if both mods are loaded.

## 1.1.0

- The mod now applies only after the Great Schism by default: from the start in games that begin after it (1066 and 1178 bookmarks), and from the moment it happens in earlier games. Before the Schism, and if it is prevented, Ecumenical Councils work as in vanilla.
- New game rule **HFCV: Head of Faith Council Veto** (After the Great Schism / Always) to apply the mod for the whole game instead.
- Fixed a line break in the Steam Workshop link of the README.

## 1.0.0

- First release.
- At Ecumenical Councils hosted by an AI who is not the Head of Faith:
  - An AI Head of Faith is added to the council when it is called, and the council is cancelled when it begins if the Head of Faith never joined it.
  - An AI Head of Faith always opposes: they start as a Conservative, are never moved to the Innovators and cannot be swayed.
  - The Head of Faith's opposition is a veto: a proposal they oppose fails even with a majority, and the result explains it. An absent Head of Faith cannot approve anything either.
- Councils hosted by a player, a player's theological puppet or the Head of Faith work as in vanilla.
- English and Spanish localization; other languages fall back to English.
