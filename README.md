<!-- header:begin (generated from project metadata) -->
<h1 align="center">
  <img src="https://raw.githubusercontent.com/seb5594/Home-Assistant-Gitea-Runner-App/dev/gitea_runner/logo.png" alt="Gitea Runner" width="286" height="160">
</h1>

<p align="center">
  <a href="https://my.home-assistant.io/redirect/supervisor_add_addon_repository/?repository_url=https%3A%2F%2Fgithub.com%2Fseb5594%2FHome-Assistant-Gitea-Runner-App"><img src="https://img.shields.io/static/v1?label=Home%20Assistant&amp;message=Add%20app%20repository&amp;color=18BCF2&amp;logo=homeassistant&amp;logoColor=white&amp;style=for-the-badge" alt="Home Assistant" height="28"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Gitea-Runner-App/releases/tag/v6.2.1"><img src="https://img.shields.io/static/v1?label=app%20version&amp;message=6.2.1&amp;color=1877A5&amp;style=for-the-badge" alt="app version" height="28"></a>
  <img src="https://img.shields.io/static/v1?label=image%20pulls&amp;message=26&amp;color=1877A5&amp;style=for-the-badge" alt="image pulls" height="28"><br>
  <img src="https://img.shields.io/static/v1?label=stage&amp;message=experimental&amp;color=2F855A&amp;style=flat" alt="stage" height="20">
  <img src="https://img.shields.io/static/v1?label=ingress&amp;message=enabled&amp;color=7C3AED&amp;style=flat" alt="ingress" height="20">
  <img src="https://img.shields.io/static/v1?label=arch%20%26%20size&amp;message=amd64%2058.7%20%C2%B7%20aarch64%2057.5%20MiB&amp;color=157F71&amp;style=flat" alt="arch &amp; size" height="20">
  <a href="https://github.com/seb5594/home-assistant-base-multi-arch"><img src="https://img.shields.io/static/v1?label=base%20image&amp;message=3.25-2026.12.0&amp;color=1877A5&amp;style=flat" alt="base image" height="20"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Gitea-Runner-App/actions/workflows/ci.yml"><img src="https://img.shields.io/github/actions/workflow/status/seb5594/Home-Assistant-Gitea-Runner-App/ci.yml?branch=dev&amp;label=checks&amp;style=flat" alt="checks" height="20"></a>
  <img src="https://img.shields.io/static/v1?label=runtime%20tests&amp;message=13%20passed&amp;color=2F855A&amp;style=flat" alt="runtime tests" height="20">
  <a href="https://github.com/seb5594/Home-Assistant-Apps/issues"><img src="https://img.shields.io/github/issues/seb5594/Home-Assistant-Gitea-Runner-App?label=issues&amp;style=flat" alt="issues" height="20"></a><br>
  <a href="https://paypal.me/seb5594"><img src="https://img.shields.io/static/v1?label=Support&amp;message=PayPal&amp;color=0070BA&amp;logo=paypal&amp;logoColor=white&amp;style=for-the-badge" alt="PayPal" height="24"></a>
  <a href="https://buymeacoffee.com/seb5594"><img src="https://raw.githubusercontent.com/seb5594/Home-Assistant-Apps/473dc258f963096745aac327df54950eb9b59066/.github/assets/support-beer.svg" alt="Buy me a beer" height="24"></a><br>
  <a href="https://github.com/seb5594/Home-Assistant-Apps#license"><img src="https://img.shields.io/github/license/seb5594/Home-Assistant-Gitea-Runner-App?label=license&amp;style=flat" alt="license" height="20"></a>
</p>
<!-- header:end -->

Brings the [Gitea Runner](https://gitea.com/gitea/runner) to Home Assistant. Gitea Actions workflows
need a runner to execute them; with this app your own Gitea builds, tests and deploys on your own
hardware, without a cloud service.

> **Experimental Home Assistant wrapper.** The app version follows the packaged upstream image.
> This does not change the wrapper's testing status. Please report what you see.

* **Minimal permissions.** No Docker, no Supervisor or Home Assistant API, no folders, no host network.
  The address of the [Gitea app by alexbelgium](https://github.com/alexbelgium/hassio-addons/tree/master/gitea)
  is already filled in; you copy one registration token, once.
* **Isolated.** Jobs run inside the app with a low priority and the highest OOM score, so a runaway
  job is stopped before it can take Home Assistant down.
* **Honest about limits.** No container jobs, no `docker build`, and Alpine instead of glibc. The
  documentation says what that means and how to run heavy builds (ESPHome, images) on another machine.
* **Guided.** The app page shows what works, has the setup steps and workflows to copy for deploying
  through the Home Assistant API or SSH. English and German.

## Install

📲 In Home Assistant open **Settings → Apps → App store → ⋮ → Repositories**, add
`https://github.com/seb5594/Home-Assistant-Gitea-Runner-App` and install **Gitea Runner**.
Older versions call these *Add-ons* and *Add-on store*. Setup, workflows and limits are in the
[documentation](gitea_runner/DOCS.md).

## How it fits together

```text
Gitea (app or any other) ◄── the runner asks for jobs ── Gitea Runner (this app)
                                                           └─ jobs run inside this app
```

The runner is the official binary. The app wires it into Home Assistant: it registers the runner,
generates its configuration and writes the setup guide.

## Development

```text
gitea_runner/
  config.yaml, translations/    options and their labels
  rootfs/usr/lib/gitea-runner/  shell libraries: options, registration, checks, status
  rootfs/etc/s6-overlay/        the runner service and the app page service
  rootfs/usr/share/gitea-runner/ the app page (plain HTML, CSS and JavaScript)
.github/tests/runtime.sh        runs inside the built image
.github/workflows/upstream.yml  follows the releases of Gitea Runner
```

The runtime test runs the libraries against a mocked Gitea with a stand-in for the registration, and
lets the real `gitea-runner` read the generated configuration.

Gitea Runner is pinned in the `Dockerfile`. The shared engine's `.scripts/upstream.py` follows
minor and patch releases within the current major, updates the pin, synchronizes the app version,
and adds a changelog entry. Major updates require approval as described below.

## Upstream versions and update approval

The app version and Dockerfile `BUILD_VERSION` match `GITEA_RUNNER_VERSION` without a leading `v`. The daily follower applies only minor and patch releases within the installed upstream major. Major Docker updates first wait for your approval in Renovate's **Dependency Dashboard**; after approval, review the generated PR and upstream breaking changes, then merge it manually. Automerge is explicitly disabled for those major PRs.

The policy lives in `.github/upstream.json` and is enforced by the shared engine, including when managed Renovate files are regenerated. Dependabot handles GitHub Actions only. Base-image or package-only updates do not invent a new upstream version; they are included in the next upstream app release. Historical Alpha versions remain in the changelog.

<!-- support:begin (generated, shared text) -->
## Say thanks ☕

I spend a lot of my free time building these projects because I genuinely enjoy turning new Home Assistant ideas into something useful and sharing them with the community. Many of the smart home gadgets I buy end up here sooner or later – preferably local and cloud-free! As much as I enjoy it, there is still a lot of time and work behind each project.

If you like one of my projects or it makes your everyday life a little easier, a GitHub star ⭐, feedback or a hot drink for my next sleepless night would mean a lot to me. Every bit of support keeps me motivated to bring more ideas to life!

[![PayPal](https://img.shields.io/static/v1?label=Support&message=PayPal&color=0070BA&logo=paypal&logoColor=white&style=for-the-badge)](https://paypal.me/seb5594) [![Buy me a beer](https://raw.githubusercontent.com/seb5594/Home-Assistant-Apps/473dc258f963096745aac327df54950eb9b59066/.github/assets/support-beer.svg)](https://buymeacoffee.com/seb5594)
<!-- support:end -->

<!-- license:begin (generated from the license file) -->
## License

[![license](https://img.shields.io/static/v1?label=license&message=MIT&color=5B6770&style=flat)](LICENSE)

Published under the [MIT License](LICENSE).
<!-- license:end -->
