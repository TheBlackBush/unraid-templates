<h1 align="center">TheBlackBush Unraid Templates</h1>

<p align="center">
  <a href="https://github.com/TheBlackBush/NPMpro"><img src="https://raw.githubusercontent.com/TheBlackBush/NPMpro/main/images/brand/npmpro-app-icon-256.png" alt="NPMpro" height="96"></a>
  &nbsp;&nbsp;
  <a href="https://github.com/TheBlackBush/bambulab_metrics_exporter"><img src="https://raw.githubusercontent.com/TheBlackBush/bambulab_metrics_exporter/main/docs/brand/png/icon-512.png" alt="bambulab-metrics-exporter" height="96"></a>
</p>

<p align="center">
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue?style=for-the-badge" alt="License MIT"></a>
  <a href="https://github.com/sponsors/TheBlackBush"><img src="https://img.shields.io/badge/sponsor_on_github-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white" alt="Sponsor on GitHub"></a>
  <a href="https://ko-fi.com/M4M11W3R7J"><img src="https://img.shields.io/badge/support_me_on_ko--fi-F16061?style=for-the-badge&logo=kofi&logoColor=f5f5f5" alt="Ko-fi"></a>
</p>

My Docker apps for [Unraid](https://unraid.net/), ready to install as Community Applications templates.

## Apps

### NPMpro

A reverse proxy with a web UI: add your domains, point them at your services and get HTTPS certificates, without writing nginx configs. A hardened fork of Nginx Proxy Manager with HTTP/3, CrowdSec, OIDC sign-in, traffic statistics and backups.

[Project](https://github.com/TheBlackBush/NPMpro) | [Unraid guide](https://github.com/TheBlackBush/NPMpro/wiki/Installation-on-Unraid) | [Support thread](https://forums.unraid.net/topic/201703-support-npmpro-reverse-proxy-with-a-web-ui/) | [Issues](https://github.com/TheBlackBush/NPMpro/issues) | [Template](templates/npmpro.xml)

### bambulab-metrics-exporter

A Prometheus exporter for Bambu Lab 3D printers, on your LAN or through Bambu Cloud, with a ready-made Grafana dashboard. It only reads and never controls the printer. Not affiliated with Bambu Lab.

[Project](https://github.com/TheBlackBush/bambulab_metrics_exporter) | [Wiki](https://github.com/TheBlackBush/bambulab_metrics_exporter/wiki) | [Issues](https://github.com/TheBlackBush/bambulab_metrics_exporter/issues) | [Template](templates/bambulab-metrics-exporter.xml)

## Install

If the app is listed in the **Apps** tab of Unraid, search for its name there and click **Install**.

To install from this repository instead, run the command for your app in the Unraid terminal:

```sh
# NPMpro
wget -O /boot/config/plugins/dockerMan/templates-user/my-NPMpro.xml \
  https://raw.githubusercontent.com/TheBlackBush/unraid-templates/main/templates/npmpro.xml

# bambulab-metrics-exporter
wget -O /boot/config/plugins/dockerMan/templates-user/my-bambulab-metrics-exporter.xml \
  https://raw.githubusercontent.com/TheBlackBush/unraid-templates/main/templates/bambulab-metrics-exporter.xml
```

Then open **Docker > Add Container**, pick the app in the **Template** list, check the settings and click **Apply**.

These commands overwrite a saved template of the same name. If the app is already installed, back up its file first: it holds your settings.

## Support

Ask in the support thread of the app if it has one, or open an issue in its repository (both linked above). Use the issues of this repository only for problems with a template itself.

## License

The templates are under the [MIT license](LICENSE). Each app has its own license, in its repository.
