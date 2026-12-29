# Release of a version

Checklist for the maintainer, and the texts of the releases. Nothing here is done automatically: the tag and the
release text are the maintainer's decision.

Published: the repository is public; v0.2.0 (2026-10-23) was the first release, then v0.3.0 (2026-10-26), v0.4.0 and v0.4.1 (2026-10-28), v0.5.0 (2026-11-16), v0.5.1 (2026-12-29). Their texts are at the end of this file.

## Before every tag

- [ ] The shipped powder fits rest on the current data: if anything that goes into a fit changed since the last
      fit (master data such as calibers, case capacities, bullets, aliases; the measured sets; model defaults in
      `packages/solver/src/params.ts`), all shipped powders are refitted and `data/fits-shipped.json` updated before
      the tag. A fit on outdated data is not shipped, whatever its figures: it no longer follows from the data and
      cannot be reproduced, since the measured sets are rebuilt in place.
- [ ] `./build.sh` passes (typecheck, unit tests, master data checks, notices, local installer).
- [ ] The app or the master data changed visibly: `pnpm docs:media` (screenshot and example report), look at
      both, commit them.
- [ ] `git status` is clean, `main` equals `origin/main`.
- [ ] The version in `apps/desktop/package.json` is the one to tag (the tag is `v` plus that version).
- [ ] The tag starts the Installers workflow (`.github/workflows/release.yml`: checks, installers for macOS,
      Windows and Linux, SHA-256 files). Only when all three are green, it creates a **draft** release with all files
      attached; the run's summary says so.
- [ ] Open the draft on GitHub (Releases), enter title ("BallisticaInterna <version>") and text (warning, what is
      new, known limitations with the issue numbers, checksum note; the draft below), then **Publish release**.
      Until then the release is not public.
- [ ] Download the installers from the release, compare the SHA-256 value with the checksum file
      (`shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256` on
      Windows) and start each once on its platform ([WINDOWS-TEST.md](WINDOWS-TEST.md) for Windows): the app opens,
      a load can be opened, the master data lists calibers, bullets and powders, the report can be viewed and saved.
- [ ] Changes of the first-start text (`DISCLAIMER_VERSION`): start the installer with `--disclaimer` once and read
      it in German and English.
- [ ] What becomes public: `git ls-files` shows no load tables, no databases, no PDFs, no local notes, no
      `fixtures/`, no `local/`, no scripts of restricted sources (they are in `local/`), no catalogue excerpts
      (testdata is synthetic).
- [ ] The known limitations in the release text and in the open issues (known-limitation label) are still true.

## Before telling a wider public

Done:

- [x] Commits under the noreply address, repository public, warning dialog checked in the real app.

Open (the maintainer decides how far to go; the points are accepted risks, not forgotten):

- [x] Name BallisticaInterna: accepted without a trademark search (maintainer's decision 2026-11-16).
- [x] Run each installer once on its platform (v0.3.0: macOS, Windows and Linux checked by the maintainer, 2026-10-26).
- [x] Per maker: terms of service and robots.txt read and noted in `data/sources.csv` (Norma and Vihtavuori
      rechecked 2026-11-16: unchanged since 2026-10-21).
- [x] Repository settings (checked 2026-10-22): description and topics set, Issues enabled, private vulnerability
      reporting enabled (SECURITY.md points to it). Still to look at: no Sponsors button, no donation links
      (CONTRIBUTING.md).
- [x] GitHub account: "Keep my email addresses private" and "Block command line pushes that expose my email" on
      (checked 2026-11-16).
- [ ] Enquiry to the liability insurer: is publishing free open-source software, and damage to third parties from
      wrong calculations, covered (enquiry to be written by the maintainer).
- [x] Impressum checked by the maintainer (2026-10-22): not needed.
- [ ] The lawyer questions below.
- [ ] Say in every announcement: this is a simulation, not load data (see the warning in the release text).

## Installers are unsigned

The installers carry no signature of a certificate authority and are not notarised (no certificate).
The macOS app is signed ad hoc only (`identity: '-'` in electron-builder.yml): without that, an arm64 app is reported
as damaged after a download, but Gatekeeper still asks for confirmation. The Windows installer is not signed at all.
Each release therefore carries SHA-256 checksums (`SHA256SUMS-*.txt`), and the release text says so. A Developer ID
and notarisation are not planned for now (cost); see issue #12 (until 0.2.0: #1 macOS, #2 Windows).

## Dependency alerts (Dependabot, `pnpm audit`)

Fixed on 2026-12-08 without forcing any version: `vue-i18n` and `@intlify/*` 11.4.27 (all alerts that ship in the app),
and in the lockfile, within the ranges electron-builder asks for, `cross-spawn` 7.1.2 and `tar` 7.5.24.
Fixed on 2026-12-29: `vite` 8.3.8 (code execution through a dev server exposed with `--host`; not used here, and vite is
not part of the app).

Open and accepted: `tar` (below 8), `minimatch` (below 11), `glob` (below 14) and `semver` (7.7.4, fixed in 7.8.6;
electron-builder 26 asks for `~7.7.3`). They come only from electron-builder
26, which builds the installers and is not part of the app; it extracts only its own downloads (Electron, NSIS).
The fixes are in new major versions that electron-builder 26 does not accept, so they are not forced with
`pnpm.overrides`. The clean fix is electron-builder 27 (`tar ^8`, `minimatch ^11`, `semver ~7.8.6`; still alpha on
2026-12-29): once it is
stable, update it, then build all three installers with the Installers workflow (started by hand) and test them.
`node-gyp` (through `@electron/rebuild`) may still pull in `tar` 7 then.

## Open questions (for a lawyer, if one is consulted later)

The maintainer decided on 2026-10-21 not to consult a lawyer before publication. The questions stay open; the
five of the review are in `local/legal-review-2026-10-21.md`. Among them:

- **Impressum** (section 5 DDG): none for now. A pure GitHub repository without a web page of its own, no
  e-mail address, no income. Whether this is enough is not clarified.
- Whether the fitting of powder parameters to publicly available laboratory loads and the listing of catalogue
  facts (section 44b UrhG, database rights) is permitted where a maker's terms or robots.txt exclude automated
  use. Rechecked 2026-11-16 for Norma and Vihtavuori: terms unchanged, reservations in plain text only, no
  machine-readable opt-out; whether a plain-text reservation suffices awaits the Federal Court of Justice (BGH).
  The decision of 2026-10-21 stands.
- How far the exclusion of liability carries for free but safety-relevant software, and whether the private
  liability insurance covers it.
- Whether the new product liability rules or the Cyber Resilience Act apply as long as there is no income.
- Donations and sponsoring: none; if ever wished, clarify with a lawyer first.

Reply template if a maker complains: [CEASE-AND-DESIST-RESPONSE.md](CEASE-AND-DESIST-RESPONSE.md).

## Text of the release v0.5.1 (published 2026-12-29)

**BallisticaInterna 0.5.1: interior ballistics for rifle handloads**

A maintenance release: Electron and the bundled libraries are updated, with security fixes. No new functions. The
calculation and the master data are unchanged: every load gives the same result as in 0.5.0.

**Warning: this is a simulation, not load data.** The calculated pressure can be too low at any fill ratio, most
at low fill. The real pressure can be higher than shown. Never load on the basis of this app alone; use only the
makers' published load data, start with the starting load and never exceed the maximum load. Reloading is
dangerous and can cause serious injury or death.

Updated since 0.5.0
- Electron 45.8.2 (was 45.0.0), the browser engine the app runs in.
- vue-i18n 11.5.3 (was 11.4.16, with known security advisories), Vue 3.5.48, Element Plus 2.14.10, Pinia 4.1.1 and
  better-sqlite3 13.2.0.
- The tools that build the app and the installers.

How accurate it is (unchanged since 0.4.0)
- Velocity: about 3.4 % rms against the makers' measured loads. Pressure: about 13 % rms, 12.8 % on loads held out
  of the fit. By powder maker the typical range is ±2 to ±5 % in velocity and ±8 to ±15 % in pressure. It is no
  safety margin.

Known limitations
- [#12](https://github.com/kiliankoller/ballistica-interna/issues/12) The installers are not signed. macOS: open the
  app once via System Settings → Privacy & Security → Open Anyway. Windows: SmartScreen: More info → Run anyway.
- [#13](https://github.com/kiliankoller/ballistica-interna/issues/13) Pressure deviates about 13 % rms from
  measured loads and can be too low at any fill ratio, most below 90 %. It is no safety margin.
- [#5](https://github.com/kiliankoller/ballistica-interna/issues/5) Handguns are not supported.
- The derived case capacities are not yet compared with measured water capacities
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#case-capacity)).
- No powders of Hodgdon, Ramshot, IMR, Winchester and Alliant (their terms forbid using the load data).

Compare the SHA-256 checksum (`SHA256SUMS-*.txt`, attached to this release) with your download before you start
an installer: `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256`
on Windows.

Provided free of charge and without warranty; liability is excluded to the extent permitted by law
([DISCLAIMER.md](https://github.com/kiliankoller/ballistica-interna/blob/main/DISCLAIMER.md)). Licences: code
GPL-3.0-or-later, data (`data/*.csv`) ODbL 1.0 with attribution (NOTICE). Not affiliated with, endorsed by or
sponsored by any maker, the C.I.P. or GRT. No outside contributions, no donations (see CONTRIBUTING.md). Security
reports: GitHub private vulnerability reporting (SECURITY.md).

## Text of the release v0.5.0 (published 2026-11-16)

**BallisticaInterna 0.5.0: interior ballistics for rifle handloads**

New: QuickLOAD load files (`.dat`) can be imported. The calculation and the master data are unchanged: every load
gives the same result as in 0.4.1.

**Warning: this is a simulation, not load data.** The calculated pressure can be too low at any fill ratio, most
at low fill. The real pressure can be higher than shown. Never load on the basis of this app alone; use only the
makers' published load data, start with the starting load and never exceed the maximum load. Reloading is
dangerous and can cause serious injury or death.

New since 0.4.1
- "Import QuickLOAD…" (toolbar and start page) opens one or more QuickLOAD load files (`.dat`) read only. Each
  becomes a new load that is not saved yet; "Save" stores it as a `.grtload` file, the QuickLOAD file stays
  unchanged. A summary lists per file where caliber, bullet and powder came from.
- Taken from the QuickLOAD file: case capacity, case and cartridge length, bullet diameter, weight, length and BC,
  groove diameter, bore area, Pmax, barrel length, charge and powder temperature. Calibers and bullets without a
  master data record are built from these values.
- Not taken: the burn values of the powder (QuickLOAD uses another form function; the powder keeps
  BallisticaInterna's fit) and the start pressure (BallisticaInterna's default). A powder that is not in the master
  data must be chosen by hand. Not affiliated with QuickLOAD.

Fixed since 0.4.1
- A changed display unit (e.g. grain instead of gram) was not saved and was back to the old one at the next start.

How accurate it is (unchanged since 0.4.0)
- Velocity: about 3.4 % rms against the makers' measured loads. Pressure: about 13 % rms, 12.8 % on loads held out
  of the fit. By powder maker the typical range is ±2 to ±5 % in velocity and ±8 to ±15 % in pressure. It is no
  safety margin.

Known limitations
- [#12](https://github.com/kiliankoller/ballistica-interna/issues/12) The installers are not signed. macOS: open the
  app once via System Settings → Privacy & Security → Open Anyway. Windows: SmartScreen: More info → Run anyway.
- [#13](https://github.com/kiliankoller/ballistica-interna/issues/13) Pressure deviates about 13 % rms from
  measured loads and can be too low at any fill ratio, most below 90 %. It is no safety margin.
- [#5](https://github.com/kiliankoller/ballistica-interna/issues/5) Handguns are not supported.
- The derived case capacities are not yet compared with measured water capacities
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#case-capacity)).
- No powders of Hodgdon, Ramshot, IMR, Winchester and Alliant (their terms forbid using the load data).

Compare the SHA-256 checksum (`SHA256SUMS-*.txt`, attached to this release) with your download before you start
an installer: `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256`
on Windows.

Provided free of charge and without warranty; liability is excluded to the extent permitted by law
([DISCLAIMER.md](https://github.com/kiliankoller/ballistica-interna/blob/main/DISCLAIMER.md)). Licences: code
GPL-3.0-or-later, data (`data/*.csv`) ODbL 1.0 with attribution (NOTICE). Not affiliated with, endorsed by or
sponsored by any maker, the C.I.P. or GRT. No outside contributions, no donations (see CONTRIBUTING.md). Security
reports: GitHub private vulnerability reporting (SECURITY.md).

## Text of the release v0.4.1 (published 2026-10-28)

**BallisticaInterna 0.4.1: interior ballistics for rifle handloads**

A maintenance release after a code review: fixes, a safer app process and a decimal comma in the German interface.
The calculation and the master data are unchanged: every result is the same as in 0.4.0.

**Warning: this is a simulation, not load data.** The calculated pressure can be too low at any fill ratio, most
at low fill. The real pressure can be higher than shown. Never load on the basis of this app alone; use only the
makers' published load data, start with the starting load and never exceed the maximum load. Reloading is
dangerous and can cause serious injury or death.

Fixed since 0.4.0
- Windows: the master data showed letters outside ASCII garbled ("500 SchÃ¼ler" instead of "500 Schüler", also
  "Ø", "×", "³" in names and notes); the Windows build read the data files in the wrong encoding. All releases up to
  0.4.0 on Windows are affected; macOS and Linux are not.
- One unreadable load file of the last session kept every other file closed and switched off the keyboard
  shortcuts at every start; it is now reported and dropped from the list. A "%" in a value (e.g. the title) no
  longer makes a file unreadable, and a title such as "007" keeps its leading zeros.
- The component editor turned the first comma of a name into a point ("6,5 x 57" became "6.5 x 57").
- Editing an own component from the settings showed an empty form the first time.
- A cleared input field was stored as 0; it is now empty and reported as missing. Text that is no number is no
  longer shown as if it had been taken.
- A ladder count that is no number left the load without a result and without a reason; it is now reported.
- Deleting an own component asks first; failed actions (saving, library, report) show their error.
- Taking a component over into a load file written with other units (inch, grain) stores the values in those units.
- A chamber whose free volume the gas of the burning charge fills up is reported instead of showing a pressure of 0
  (no published load reaches it).

Also new
- German interface: numbers with a decimal comma (input with comma or point); load files keep the point. The chart
  axes no longer use the system's thousands separator.
- The app windows run sandboxed; the window can read and overwrite only files chosen in a dialog or open in the last
  session, and cannot navigate to other pages.
- The chart follows a change between light and dark.

How accurate it is (unchanged since 0.4.0)
- Velocity: about 3.4 % rms against the makers' measured loads. Pressure: about 13 % rms, 12.8 % on loads held out
  of the fit. By powder maker the typical range is ±2 to ±5 % in velocity and ±8 to ±15 % in pressure. It is no
  safety margin.

Known limitations
- [#12](https://github.com/kiliankoller/ballistica-interna/issues/12) The installers are not signed. macOS: open the
  app once via System Settings → Privacy & Security → Open Anyway. Windows: SmartScreen: More info → Run anyway.
- [#13](https://github.com/kiliankoller/ballistica-interna/issues/13) Pressure deviates about 13 % rms from
  measured loads and can be too low at any fill ratio, most below 90 %. It is no safety margin.
- [#5](https://github.com/kiliankoller/ballistica-interna/issues/5) Handguns are not supported.
- The derived case capacities are not yet compared with measured water capacities
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#case-capacity)).
- No powders of Hodgdon, Ramshot, IMR, Winchester and Alliant (their terms forbid using the load data).

Compare the SHA-256 checksum (`SHA256SUMS-*.txt`, attached to this release) with your download before you start
an installer: `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256`
on Windows.

Provided free of charge and without warranty; liability is excluded to the extent permitted by law
([DISCLAIMER.md](https://github.com/kiliankoller/ballistica-interna/blob/main/DISCLAIMER.md)). Licences: code
GPL-3.0-or-later, data (`data/*.csv`) ODbL 1.0 with attribution (NOTICE). Not affiliated with, endorsed by or
sponsored by any maker, the C.I.P. or GRT. No outside contributions, no donations (see CONTRIBUTING.md). Security
reports: GitHub private vulnerability reporting (SECURITY.md).

## Text of the release v0.4.0 (published 2026-10-28)

**BallisticaInterna 0.4.0: interior ballistics for rifle handloads**

It calculates pressure, velocity and energy of a rifle load over the bullet's travel and opens and saves
`.grtload` files. Compatible with the .grtload file format of Gordon's Reloading Tool (not affiliated with, not
checked by GRT).

**Warning: this is a simulation, not load data.** The calculated pressure can be too low at any fill ratio, most
at low fill: on loads held out of the fit the measured pressure was up to 34 % above the calculation in 19 of 20
loads below 80 % fill (single loads up to 56 %), and still up to 21 % at 90 … 100 %. The real pressure can be
higher than shown. Never load on the basis of this app alone; use only the makers' published load data, start
with the starting load and never exceed the maximum load. Reloading is dangerous and can cause serious injury or
death.

What is new since 0.3.0
- Bullet friction: the friction against the bore now brakes the bullet instead of only taking energy from the gas.
  All 46 shipped powders are refitted. At low fill ratios the pressure is calculated less too low (held out below
  80 % fill: on average 5 % too low, was 15 %); in exchange the pressure scatters slightly more and the fast
  Vihtavuori powders are calculated too high.
- Warnings in three levels (danger, caution, note) next to the result and in the report. Each result shows how far
  the measured pressure exceeded the calculation in the tests at its fill ratio (95 % of the loads and the worst
  case). A caution appears when the C.I.P. maximum pressure lies within that deviation.
- The optimal barrel time (OBT) is marked as an empirical rule (barrel vibration), not a result of the interior
  ballistics.
- The first-start notice states the figures of this version (it is shown again once).
- Accuracy checked again
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#accuracy)).
- Master data unchanged: 486 calibers, about 1750 bullets, 46 powder models (Reload Swiss 9, Vihtavuori 19,
  Lovex 7, Norma 6, Rottweil 5).

How accurate it is
- Velocity: about 3.4 % rms against the makers' measured loads. Checked on customer loads of Reload Swiss that
  were not used for fitting: 4.7 % (standard rifles), 3.5 % (magnum); the model is about 2.5 % slow on them.
- Pressure: about 13 % rms, 12.8 % on loads held out of the fit, on average 0.8 % too high. By powder maker the
  typical range is ±2 to ±5 % in velocity and ±8 to ±15 % in pressure. It is no safety margin.

Known limitations
- [#12](https://github.com/kiliankoller/ballistica-interna/issues/12) The installers are not signed. macOS: open the
  app once via System Settings → Privacy & Security → Open Anyway. Windows: SmartScreen: More info → Run anyway.
- [#13](https://github.com/kiliankoller/ballistica-interna/issues/13) Pressure deviates about 13 % rms from
  measured loads and can be too low at any fill ratio, most below 90 %. It is no safety margin.
- [#5](https://github.com/kiliankoller/ballistica-interna/issues/5) Handguns are not supported.
- The derived case capacities are not yet compared with measured water capacities
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#case-capacity)).
- No powders of Hodgdon, Ramshot, IMR, Winchester and Alliant (their terms forbid using the load data).

Compare the SHA-256 checksum (`SHA256SUMS-*.txt`, attached to this release) with your download before you start
an installer: `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256`
on Windows.

Provided free of charge and without warranty; liability is excluded to the extent permitted by law
([DISCLAIMER.md](https://github.com/kiliankoller/ballistica-interna/blob/main/DISCLAIMER.md)). Licences: code
GPL-3.0-or-later, data (`data/*.csv`) ODbL 1.0 with attribution (NOTICE). Not affiliated with, endorsed by or
sponsored by any maker, the C.I.P. or GRT. No outside contributions, no donations (see CONTRIBUTING.md). Security
reports: GitHub private vulnerability reporting (SECURITY.md).

## Text of the release v0.3.0 (published 2026-10-26)

**BallisticaInterna 0.3.0: interior ballistics for rifle handloads**

It calculates pressure, velocity and energy of a rifle load over the bullet's travel and opens and saves
`.grtload` files. Compatible with the .grtload file format of Gordon's Reloading Tool (not affiliated with, not
checked by GRT).

**Warning: this is a simulation, not load data.** The calculated pressure can be too low: at fill ratios below
about 90 % it is on average too low (below 80 %: about 15 %, single loads up to 40 %), so the real pressure can be
higher than shown. Never load on the basis of this app alone; use only the makers' published load data, start
with the starting load and never exceed the maximum load. Reloading is dangerous and can cause serious injury or
death.

What is new since 0.2.0
- Burn law: the burn rate grows with p^0.9 (Vieille's law) instead of proportionally to the pressure; all shipped
  powders are refitted. The rise of the pressure from start to maximum load now matches the measured one.
- Case capacities: 37 rifle calibers take their capacity from the fill ratios of the Reload Swiss load data guide,
  the others an estimate from the C.I.P. outline. The app says which, next to the caliber and the result.
- New warnings: slow powder loosely filled (secondary explosion effect), the worst case of the tests at the load's
  fill ratio next to every result, and an estimated case capacity. A powder counts as slow by its calculated
  pressure in a fixed reference load, so the rule holds for powders of every maker and for own powders.
- The first-start notice states the figures of this version (it is shown again once).
- Accuracy checked again on measured sets rebuilt from the shipped master data
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#accuracy)).
- New powders: Lovex S060, S062, S065, S070, D073.4, D073.5 and D073.6, fitted to the Lovex reloading guide, which
  gives the pressure of maximum loads only (the app notes this next to the powder).
- All powders refitted on the measured sets rebuilt from the current master data. The mean calculated pressure is
  now 2.0 % below the measured one (was 1.3 %), mostly through Reload Swiss RS62 and Vihtavuori N530; the warnings
  use the figures of these fits.
- 46 powder models (Reload Swiss 9, Vihtavuori 19, Lovex 7, Norma 6, Rottweil 5): Norma MRP (discontinued) is no longer
  shipped: too few measured loads with a matching bullet to fit it again (4 with pressure; it can be added as an
  own powder). About 1750 bullets (was about 1560), new: the lead-free bullets of Fox Bullets (51,
  with length) and the rifle bullets of Sellier & Bellot (65, most without a published length); same-named Styria Arms bullets now tell hollow point or tip apart.

How accurate it is
- Velocity: about 3.5 % rms against the makers' measured loads. Checked on customer loads of Reload Swiss that
  were not used for fitting: 4.3 % (standard rifles), 3.1 % (magnum).
- Pressure: 11.5 % (magnum) to 12.3 % (standard) rms, 13.3 % on loads held out of the fit, on average 2 % too low.
  It is no safety margin.

Known limitations
- [#12](https://github.com/kiliankoller/ballistica-interna/issues/12) The installers are not signed. macOS: open the
  app once via System Settings → Privacy & Security → Open Anyway. Windows: SmartScreen: More info → Run anyway.
- [#13](https://github.com/kiliankoller/ballistica-interna/issues/13) Pressure deviates about 12 % rms from
  measured loads, and at fill ratios below 90 % it is calculated too low. It is no safety margin.
- [#5](https://github.com/kiliankoller/ballistica-interna/issues/5) Handguns are not supported.
- The derived case capacities are not yet compared with measured water capacities
  ([docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md#case-capacity)).
- No powders of Hodgdon, Ramshot, IMR, Winchester and Alliant (their terms forbid using the load data).

Compare the SHA-256 checksum (`SHA256SUMS-*.txt`, attached to this release) with your download before you start
an installer: `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256`
on Windows.

Provided free of charge and without warranty; liability is excluded to the extent permitted by law
([DISCLAIMER.md](https://github.com/kiliankoller/ballistica-interna/blob/main/DISCLAIMER.md)). Licences: code
GPL-3.0-or-later, data (`data/*.csv`) ODbL 1.0 with attribution (NOTICE). Not affiliated with, endorsed by or
sponsored by any maker, the C.I.P. or GRT. No outside contributions, no donations (see CONTRIBUTING.md). Security
reports: GitHub private vulnerability reporting (SECURITY.md).

## Text of the release v0.2.0

**BallisticaInterna 0.2.0: interior ballistics for rifle handloads**

It calculates pressure, velocity and energy of a rifle load over the bullet's travel and opens and saves
`.grtload` files. Compatible with the .grtload file format of Gordon's Reloading Tool (not affiliated with, not
checked by GRT).

**Warning: this is a simulation, not load data.** The calculated pressure can be too low: at fill ratios below
about 90 % it is on average clearly too low (60 to 70 %: about 32 % too low), so the real pressure can be higher
than shown. For Vihtavuori powders the pressure is assumed, not measured. Never load on the basis of this app
alone; use only the makers' published load data, start with the starting load and never exceed the maximum
load. Reloading is dangerous and can cause serious injury or death.

What is in it
- 486 C.I.P. calibers, about 1560 bullets of Berger, Nosler, Hornady, Sierra, Lapua, Norma, Speer, Barnes and
  Styria Arms, 40 powder models (Reload Swiss, Vihtavuori, Norma, Rottweil), each record with its source.
- Own library for calibers, bullets and powders; master data stays read only.
- Load ladder, comparison of loads, cartridge and chamber drawing, PDF report (view or save).
- Warnings for a short jump, a missing bullet length, an estimated bulk density and a too slow twist.

How accurate it is
- Velocity: about 4 to 5 % rms against the makers' measured loads; 75 % of the loads within 5 %. Checked on
  customer loads of Reload Swiss that were not used for fitting: 5.0 % (standard rifles), 3.6 % (magnum).
- Pressure: 12 % (magnum) to 20 % (standard) rms. It is no safety margin.
- Details: [docs/MODEL.md](https://github.com/kiliankoller/ballistica-interna/blob/main/docs/MODEL.md).

Known limitations (each has an issue)
- [#1](https://github.com/kiliankoller/ballistica-interna/issues/1) macOS: not signed with a Developer ID, not
  notarised. Open the app once via System Settings → Privacy & Security → Open Anyway.
- [#2](https://github.com/kiliankoller/ballistica-interna/issues/2) Windows: not code-signed. SmartScreen: More
  info → Run anyway.
- [#3](https://github.com/kiliankoller/ballistica-interna/issues/3) Pressure deviates 12 % (magnum) to 20 %
  (standard rifles) rms from measured loads. It is no safety margin.
- [#4](https://github.com/kiliankoller/ballistica-interna/issues/4) Low fill ratios (below 90 %): velocity and
  pressure are calculated too low.
- [#5](https://github.com/kiliankoller/ballistica-interna/issues/5) Handguns are not supported.
- No powders of Hodgdon, Ramshot, IMR, Winchester and Alliant (their terms forbid using the load data).

Compare the SHA-256 checksum (`SHA256SUMS-*.txt`, attached to this release) with your download before you start
an installer: `shasum -a 256 <file>` on macOS, `sha256sum <file>` on Linux, `certutil -hashfile <file> SHA256`
on Windows.

Provided free of charge and without warranty; liability is excluded to the extent permitted by law
([DISCLAIMER.md](https://github.com/kiliankoller/ballistica-interna/blob/main/DISCLAIMER.md)). Licences: code
GPL-3.0-or-later, data (`data/*.csv`) ODbL 1.0 with attribution (NOTICE). Not affiliated with, endorsed by or
sponsored by any maker, the C.I.P. or GRT. No outside contributions, no donations (see CONTRIBUTING.md). Security
reports: GitHub private vulnerability reporting (SECURITY.md).
