# Current release checks · 0.10.0-beta.4

Current build and package records are listed in [the manifest](../release-manifest.json). Their PASS results cover only the stated software and payload checks. The owner approved publication on 2026-11-03. No new native Windows or macOS lifecycle campaign was run for this release. Existing historical checks below retain their original versions and are not evidence of reruns on 0.10.0-beta.4.

# Prüfnachweise / Qualification evidence

## Aktuelle Version 0.9.0-beta.4.3 / Current version

- [Mac](macos-beta4-3.json): installiertes Human-DMG, bestätigter Bubble-Rang, Betragserhalt und normales Beenden / installed HUMAN DMG, confirmed Bubble rank, amount preservation and normal quit.
- [Windows](windows-beta4-3.json): reguläres NSIS-Update in Windows 10 Home, bestätigter Bubble-Rang und gespeicherter Stand nach normalem Beenden / normal NSIS update in Windows 10 Home, confirmed Bubble rank and persisted state after normal quit.
- [Paketidentität](packages-beta4-3.json): Quellstand, Dateigrößen, SHA-256, Laufzeitabhängigkeiten, Signaturgrenzen / source identity, sizes, hashes, runtime dependencies and signing limits.
- [Software](software-beta4-3.json): Tests und Rendererprüfung; kein Hörnachweis / tests and renderer checks; not evidence of hearing.
- [Bilder](images-beta4-3.json): echte unveränderte deutsche 4.3-Mac-Aufnahmen mit synthetischen Daten / genuine unchanged German 4.3 Mac captures using synthetic data.

Die öffentlichen JSON-Dateien sind bereinigte Zusammenfassungen. Sie enthalten keine privaten Profilpfade, Rohlogs, Rechnerkonten oder Sicherungen. Die ursprünglichen Nachweise bleiben privat erhalten. PASS gilt jeweils nur für den ausdrücklich genannten Umfang.

The public JSON files are sanitized summaries, without private profile paths, raw logs, computer accounts or backups. Original evidence is retained privately. PASS applies only to the stated scope.

## Versionsgebundene frühere Prüfung / Version-bound earlier checks

[Beta-4-Prüfgeschichte](beta4-series-qualification.json) trennt die tatsächlich geprüften Versionen 4, 4.1 und 4.2. Diese Abläufe wurden nicht als neue 4.3-Nativläufe ausgegeben. 4.3 wurde nicht erneut auf Neustart, Recovery, Audio oder Deinstallation nativ geprüft.

[Beta-4 qualification history](beta4-series-qualification.json) identifies the actual tested versions 4, 4.1 and 4.2. These are not claimed as new native 4.3 runs. Restart, recovery, audio and uninstall were not retested natively with 4.3.

Alle übrigen bisherigen JSON-Dateien in diesem Verzeichnis sind unveränderte historische Nachweise der öffentlichen Beta 2. Ihre eigenen Versions-, Paket- und Bildidentitäten gelten weiter; sie sind keine 4.3-Abnahme. Die historischen englischen Dateien `images/workspace.png` und `images/player-display.png` bleiben erhalten. Die aktuellen README-Bilder sind deutsch und im neuen Bildnachweis zugeordnet.

All other pre-existing JSON files in this directory are unchanged historical evidence for public beta 2. Their own version, package and image identities remain valid; they do not qualify 4.3. Historical English files `images/workspace.png` and `images/player-display.png` remain available. Current README images are German and mapped in the new image receipt.
