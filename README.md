# harness for TOS 7 (TerraMaster App Center package)

A TOS 7 Docker application package for harness 3.3.0,
packaged unmodified from the official upstream Docker image.
Official site: https://www.harness.io/open-source
Help / documentation: https://github.com/harness/harness
Source repository: https://github.com/fe2131-art/tos-harness
Publisher: fe2131-art

## Package contents

The submitted package (`harness-fe2131art.tar.gz`, attached to this
repository's Releases) contains exactly four files at the root:
`config.ini`, `harness-fe2131art.lang`, `harness-fe2131art.svg` and
`docker-compose.yml`, per Chapter 9 of the TOS 7 Application
Development Guide. This repository holds the package sources
(`src/`), the build script (`build_packages.py`) and the upstream
licence text (`upstream-LICENSE.txt`).

## Privacy policy

Privacy policy: this package stores all application data only in its TOS data folder on this NAS. The packager collects no personal data. Retention period: data is retained only until the user deletes it in the application or uninstalls with data deletion; nothing is retained by the packager. User rights: users can access, correct and delete all of their data at any time through the application and the NAS file manager. Deletion channel: delete the data in the application, remove the app data folder in the NAS file manager, or uninstall with data deletion. Third-party sharing: no data is shared with third parties except as stated in the third-party API disclosure below, and the data actually sent at runtime is limited to what that disclosure states. Security measures: keep the NAS and this application updated, protect the NAS account with a strong password, and use the application on a trusted network as described above. Privacy policy URL: https://github.com/fe2131-art/tos-harness#privacy-policy Licence: packaged unmodified from the official upstream Docker image under the Apache-2.0 licence; the full licence text and attribution are in the public source repository https://github.com/fe2131-art/tos-harness (upstream-LICENSE.txt) and all trademarks belong to their owners. Third-party API disclosure: as packaged the Harness Open Source server sends no usage metrics (the upstream metrics the image enables by default, to https://stats.drone.ci/api/v1/gitness with a PostHog submitter, are disabled) and contacts outside systems only for things you configure or trigger yourself, such as importing a repository from an external Git URL, delivering webhooks to URLs you set, or SMTP/OIDC sign-in if you configure them. On startup it also downloads the Drone plugin catalog zip from github.com (bradrydzewski/plugins); nothing of yours is sent with that request. Nothing is sent to Harness or this package's publisher otherwise. The web UI at http://<NAS>:18987/ is plain HTTP: sign-up is open only until the first account claims administrator, public spaces/repositories are disabled, and no Docker socket is passed in, so CI pipeline execution and Gitspaces cannot run; keep the port on a trusted LAN only and never expose it to the internet.

## Licence

Upstream licence: Apache-2.0
(full text in `upstream-LICENSE.txt`). This packaging is not
affiliated with or endorsed by the upstream project; all
trademarks belong to their owners.

## Third-party API disclosure

Third-party API disclosure: as packaged the Harness Open Source server sends no usage metrics (the upstream metrics the image enables by default, to https://stats.drone.ci/api/v1/gitness with a PostHog submitter, are disabled) and contacts outside systems only for things you configure or trigger yourself, such as importing a repository from an external Git URL, delivering webhooks to URLs you set, or SMTP/OIDC sign-in if you configure them. On startup it also downloads the Drone plugin catalog zip from github.com (bradrydzewski/plugins); nothing of yours is sent with that request. Nothing is sent to Harness or this package's publisher otherwise. The web UI at http://<NAS>:18987/ is plain HTTP: sign-up is open only until the first account claims administrator, public spaces/repositories are disabled, and no Docker socket is passed in, so CI pipeline execution and Gitspaces cannot run; keep the port on a trusted LAN only and never expose it to the internet.
