# akou for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for akou 1.8.3,
packaged unmodified from the official upstream Docker image.
Official site: https://geiserx.github.io/akou/
Help / documentation: https://github.com/GeiserX/akou
Source repository: https://github.com/fe2131-art/tos-akou
Publisher: fe2131-art

## Package contents

The submitted package (`akou-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `akou-fe2131art.lang`, `akou-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-akou#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the GPL-3.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-akou (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: no telemetry, analytics or update checks. The app itself contacts no external host except huggingface.co, to download speech models (about 3 GB on the first job: Parakeet, voice-activity and speaker models, each file checked against its pinned SHA-256). A cloud speech provider is off by default and is not enabled in this package; webhooks go only to the hosts an API key allows. It runs as a non-root user (1000:1000). There are no fixed default credentials: create an API key with `akou keys create` in the running container. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet.

## Licence

Upstream licence: GPL-3.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: no telemetry, analytics or update checks. The app itself contacts no external host except huggingface.co, to download speech models (about 3 GB on the first job: Parakeet, voice-activity and speaker models, each file checked against its pinned SHA-256). A cloud speech provider is off by default and is not enabled in this package; webhooks go only to the hosts an API key allows. It runs as a non-root user (1000:1000). There are no fixed default credentials: create an API key with `akou keys create` in the running container. The web UI is plain HTTP (no TLS), so keep it on a trusted LAN only and never expose it directly to the internet.
