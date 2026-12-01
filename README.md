# Home Assistant Apps: Gerrit Jan de Bruin

[![Add repository to Home Assistant](https://my.home-assistant.io/badges/supervisor_add_addon_repository.svg)](https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fgerritjandebruin%2Fha-apps)

## Apps

### [Fava][fava]

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]
![Supports armhf Architecture][armhf-shield]
![Supports armv7 Architecture][armv7-shield]
![Supports i386 Architecture][i386-shield]

Fava is a web interface for [Beancount](https://beancount.github.io/), a double-entry bookkeeping system.

### [Vrijbaan][vrijbaan]

![Supports aarch64 Architecture][aarch64-shield]
![Supports amd64 Architecture][amd64-shield]

Live matrix signs and measured speeds ahead of you on Dutch motorways, from NDW open data. Uses a
prebuilt image from [vrijbaan](https://github.com/gerritjandebruin/vrijbaan); see its [documentation][vrijbaan-docs] for the registry setup.

## Installation

1. Click the button above, or add the repository manually in the app store of Home Assistant (**Settings → Apps**, then **⋮ → Repositories**). Home Assistant called apps "add-ons" before 2026.2.
   ```
   https://github.com/gerritjandebruin/ha-apps
   ```
2. Search for the desired app and click **Install**.

---

_This repository was created with the help of [Claude Sonnet](https://www.anthropic.com/claude) by Anthropic._

[fava]: fava/
[vrijbaan]: vrijbaan/
[vrijbaan-docs]: vrijbaan/DOCS.md
[aarch64-shield]: https://img.shields.io/badge/aarch64-yes-green.svg
[amd64-shield]: https://img.shields.io/badge/amd64-yes-green.svg
[armhf-shield]: https://img.shields.io/badge/armhf-yes-green.svg
[armv7-shield]: https://img.shields.io/badge/armv7-yes-green.svg
[i386-shield]: https://img.shields.io/badge/i386-yes-green.svg
