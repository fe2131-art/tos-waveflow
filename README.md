# waveflow for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for waveflow 2.5.0,
packaged unmodified from the official upstream Docker image.
Official site: https://waveflow.app/server
Help / documentation: https://github.com/InstaZDLL/waveflow-server
Source repository: https://github.com/fe2131-art/tos-waveflow
Publisher: fe2131-art

## Package contents

The submitted package (`waveflow-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `waveflow-fe2131art.lang`, `waveflow-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-waveflow#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the AGPL-3.0-only licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-waveflow (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: at its defaults the server sends nothing on its own, and this package also turns the update check (download.waveflow.app), remote station artwork and the ListenBrainz scrobble destination off. Metadata enrichment (Last.fm, Deezer, TheAudioDB), LRCLIB lyrics, scrobbling (ListenBrainz, Maloja, Last.fm), podcasts and OIDC sign-in need operator settings and keys that are not configured in this package, so none of those services is contacted; no analytics or telemetry is sent. Authentication: there is no default account and no open registration; until the first account exists the server writes a one-time setup token to the setup-token file in the app data folder (owner-only, never printed to the log), which you enter on the setup screen to create the administrator account, so there is no claim window and no packaged credential; the token file is deleted once the first account exists and further accounts are created by the administrator. Plain HTTP: keep port 19022 on a trusted LAN or behind your own reverse proxy or VPN and do not expose it directly to the internet.

## Licence

Upstream licence: AGPL-3.0-only
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: at its defaults the server sends nothing on its own, and this package also turns the update check (download.waveflow.app), remote station artwork and the ListenBrainz scrobble destination off. Metadata enrichment (Last.fm, Deezer, TheAudioDB), LRCLIB lyrics, scrobbling (ListenBrainz, Maloja, Last.fm), podcasts and OIDC sign-in need operator settings and keys that are not configured in this package, so none of those services is contacted; no analytics or telemetry is sent. Authentication: there is no default account and no open registration; until the first account exists the server writes a one-time setup token to the setup-token file in the app data folder (owner-only, never printed to the log), which you enter on the setup screen to create the administrator account, so there is no claim window and no packaged credential; the token file is deleted once the first account exists and further accounts are created by the administrator. Plain HTTP: keep port 19022 on a trusted LAN or behind your own reverse proxy or VPN and do not expose it directly to the internet.
