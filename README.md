[فارسی — رفتن به نسخه فارسی](#readme-persian)

# MeshGate VPN

![MeshGate VPN logo](assets/logo.png)

### 🌐 اینترنت آزادتر، اتصال هوشمندتر، کنترل بیشتر!

مش گیت راهی برای تبدیل دستگاه‌های سازگار شما به دروازه‌های خروجی اینترنت شخصی است؛ از رایانه خانگی گرفته تا سرور VPS.

با تکیه بر قابلیت‌های **Tailscale و WireGuard**، می‌توانید دستگاه‌های خود را به یک شبکه خصوصی متصل کنید و ترافیک اینترنت را از طریق دستگاه موردنظرتان عبور دهید.

🔹 بدون نیاز به ساخت پروتکل VPN اختصاصی  
🔹 بدون وابستگی اجباری به یک ارائه‌دهنده VPS  
🔹 قابل استفاده با دستگاه‌های سازگار در موقعیت‌های مختلف  
🔹 همراه با راهنماهای راه‌اندازی، امنیت و عیب‌یابی

**یک شبکه خصوصی، چندین دستگاه، یک دروازه خروجی تحت کنترل شما.**

**A practical, device-independent method for using compatible devices as personal VPN exit gateways with Tailscale.**

MeshGate VPN documents how to configure a compatible internet-connected device as an exit node and route another device's internet traffic through it.

MeshGate is not a VPN application, a new VPN protocol, or an infrastructure provider. It is a collection of guides explaining how to use existing Tailscale functionality.

## What it helps you do

- Use a compatible VPS, Windows PC, or Linux machine as an exit node.
- Route supported client devices through that exit node.
- Understand the difference between a gateway device and a client device.
- Configure and verify the connection.
- Troubleshoot common connectivity and routing problems.
- Understand the security, privacy, and performance trade-offs.

## How it works

MeshGate uses:

- **Tailscale** for device coordination, identity, and network management.
- **WireGuard** for encrypted network traffic.
- **Exit nodes** to route a device's internet traffic through another device.

Tailscale can establish direct peer-to-peer connections or use encrypted relay paths when direct connectivity is unavailable. The connection method can affect latency and throughput.

## Visual overview

### Quick start

![MeshGate VPN quick-start guide](assets/quick-start.jpeg)

### Architecture

![MeshGate VPN architecture diagram](diagrams/architecture.png)

### Traffic flow

![MeshGate VPN traffic-flow diagram](diagrams/traffic-flow.jpeg)

## Documentation

| Document | Purpose |
|---|---|
| [Architecture](docs/architecture.md) | Overall architecture and device roles |
| [How it works](docs/how-it-works.md) | Connection and traffic flow |
| [Security and privacy](docs/security-and-privacy.md) | Security and privacy considerations |
| [Limitations](docs/limitations.md) | Compatibility and operational limitations |
| [Troubleshooting](docs/troubleshooting.md) | Common problems and diagnostic steps |
| [Advanced VPS setup](guides/vps-advanced-setup.md) | VPS exit-node configuration |
| [Windows exit node](guides/windows-exit-node.md) | Windows exit-node configuration |
| [Linux exit node](guides/linux-exit-node.md) | Linux exit-node configuration |
| [Mobile clients](guides/mobile-clients.md) | Android and iOS client configuration |

## Requirements

- A Tailscale account and tailnet.
- Tailscale installed on the gateway and client devices.
- A supported device and operating system.
- Permission to approve or use exit nodes in the tailnet.
- A working internet connection on the gateway.

Start here:

- [Tailscale downloads](https://tailscale.com/download)
- [Tailscale login](https://login.tailscale.com/)
- [Official exit-node documentation](https://tailscale.com/docs/features/exit-nodes)

## Important distinction

A device that acts as an exit node provides the internet connection used by client devices. A client device selects and uses an available exit node.

Not every device or operating system supports acting as an exit node. Check the relevant platform guide before choosing a gateway.

## License

Unless otherwise noted, the original documentation and diagrams in this repository are licensed under **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)**.

This license does not grant rights to third-party trademarks, logos, screenshots, or materials not owned by the project author. Those remain subject to their respective rights and licenses. See [LICENSE](LICENSE) and the official [license text](https://creativecommons.org/licenses/by-nc-sa/4.0/).

## Repository policies and contribution

- [License](LICENSE) — licensing terms for original project documentation and diagrams.
- [Security policy](SECURITY.md) — how to report security-related concerns.
- [Contribution guidelines](CONTRIBUTING.md) — how to propose documentation improvements.

## Disclaimer

This project is provided for educational and informational purposes only. Users are solely responsible for their configurations and use of this methodology. The author does not operate or control the VPN infrastructure and accepts no responsibility for misuse, security incidents, service interruptions, data loss, or consequences arising from its use. No guarantees are made regarding availability, performance, anonymity, privacy, or compatibility. Users must comply with applicable laws and third-party service terms. Use this method at your own risk.

---

<a id="readme-persian"></a>
## نسخه فارسی — MeshGate VPN

[English — بازگشت به نسخه انگلیسی](#meshgate-vpn)

**روشی کاربردی و مستقل از نوع دستگاه برای استفاده از دستگاه‌های سازگار به‌عنوان دروازه خروجی VPN شخصی با کمک Tailscale.**

MeshGate VPN مستند می‌کند که چگونه می‌توان یک دستگاه سازگار و متصل به اینترنت را به‌عنوان Exit Node پیکربندی کرد و ترافیک اینترنت دستگاه دیگری را از طریق آن عبور داد.

MeshGate یک اپلیکیشن VPN، پروتکل VPN جدید یا ارائه‌دهنده زیرساخت نیست. این پروژه مجموعه‌ای از راهنماها برای استفاده از قابلیت‌های موجود Tailscale است.

## این پروژه چه کمکی می‌کند؟

- استفاده از VPS، رایانه Windows یا دستگاه Linux سازگار به‌عنوان Exit Node.
- هدایت ترافیک اینترنت دستگاه‌های کلاینت از طریق Exit Node.
- شناخت تفاوت دستگاه دروازه و دستگاه کلاینت.
- پیکربندی و بررسی اتصال.
- عیب‌یابی مشکلات رایج اتصال و مسیریابی.
- شناخت ملاحظات امنیتی، حریم خصوصی و عملکرد.

## نحوه کار

MeshGate از فناوری‌های زیر استفاده می‌کند:

- **Tailscale** برای هماهنگی دستگاه‌ها، هویت و مدیریت شبکه.
- **WireGuard** برای رمزنگاری ترافیک شبکه.
- **Exit Node** برای هدایت ترافیک اینترنت یک دستگاه از طریق دستگاه دیگر.

Tailscale می‌تواند اتصال مستقیم بین دستگاه‌ها برقرار کند یا در صورت امکان‌ناپذیر بودن اتصال مستقیم، از مسیرهای رله‌شده و رمزنگاری‌شده استفاده کند. نوع اتصال می‌تواند بر تأخیر و سرعت تأثیر بگذارد.

## نمای کلی تصویری

### راه‌اندازی سریع

![راهنمای شروع سریع MeshGate VPN](assets/quick-start.jpeg)

### معماری

![نمودار معماری MeshGate VPN](diagrams/architecture.png)

### جریان ترافیک

![نمودار جریان ترافیک MeshGate VPN](diagrams/traffic-flow.jpeg)

## مستندات

| سند | کاربرد |
|---|---|
| [معماری](docs/architecture.md) | معماری کلی و نقش دستگاه‌ها |
| [نحوه کار](docs/how-it-works.md) | نحوه اتصال و جریان ترافیک |
| [امنیت و حریم خصوصی](docs/security-and-privacy.md) | ملاحظات امنیتی و حریم خصوصی |
| [محدودیت‌ها](docs/limitations.md) | محدودیت‌های سازگاری و عملیاتی |
| [عیب‌یابی](docs/troubleshooting.md) | مشکلات رایج و مراحل عیب‌یابی |
| [راه‌اندازی پیشرفته VPS](guides/vps-advanced-setup.md) | راه‌اندازی Exit Node روی VPS |
| [Exit Node در Windows](guides/windows-exit-node.md) | راه‌اندازی Exit Node روی Windows |
| [Exit Node در Linux](guides/linux-exit-node.md) | راه‌اندازی Exit Node روی Linux |
| [کلاینت‌های موبایل](guides/mobile-clients.md) | راه‌اندازی کلاینت‌های Android و iOS |

## پیش‌نیازها

- حساب Tailscale و یک tailnet.
- نصب Tailscale روی دستگاه دروازه و دستگاه‌های کلاینت.
- دستگاه و سیستم‌عامل پشتیبانی‌شده.
- مجوز تأیید یا استفاده از Exit Node در tailnet.
- اتصال اینترنت فعال روی دستگاه دروازه.

از اینجا شروع کنید:

- [دریافت Tailscale](https://tailscale.com/download)
- [ورود به Tailscale](https://login.tailscale.com/)
- [مستندات رسمی Exit Node](https://tailscale.com/docs/features/exit-nodes)

## یک تفاوت مهم

دستگاهی که به‌عنوان Exit Node عمل می‌کند، اتصال اینترنت مورد استفاده دستگاه‌های کلاینت را فراهم می‌کند. دستگاه کلاینت، Exit Node در دسترس را انتخاب کرده و از آن استفاده می‌کند.

همه دستگاه‌ها یا سیستم‌عامل‌ها قابلیت فعالیت به‌عنوان Exit Node را ندارند. پیش از انتخاب دستگاه دروازه، راهنمای مربوط به همان پلتفرم را بررسی کنید.

## مجوز

مگر آنکه خلاف آن ذکر شده باشد، مستندات و نمودارهای اصلی این مخزن تحت مجوز **Creative Commons Attribution-NonCommercial-ShareAlike 4.0 International (CC BY-NC-SA 4.0)** منتشر می‌شوند.

این مجوز حقوق استفاده از علائم تجاری، لوگوها، اسکرین‌شات‌ها یا محتوای متعلق به اشخاص ثالث را اعطا نمی‌کند. این موارد تابع حقوق و مجوزهای مربوط به خود هستند. فایل [LICENSE](LICENSE) و [متن رسمی مجوز](https://creativecommons.org/licenses/by-nc-sa/4.0/) را مطالعه کنید.

## سیاست‌های مخزن و مشارکت

- [مجوز](LICENSE) — شرایط مجوز برای مستندات و نمودارهای اصلی پروژه.
- [سیاست امنیتی](SECURITY.md) — نحوه گزارش نگرانی‌های مرتبط با امنیت.
- [راهنمای مشارکت](CONTRIBUTING.md) — نحوه پیشنهاد بهبودهای مستندات.

## سلب مسئولیت

این پروژه صرفاً با اهداف آموزشی و اطلاع‌رسانی ارائه شده است.

مسئولیت کامل نحوه پیکربندی، راه‌اندازی و استفاده از روش‌های توضیح‌داده‌شده در این مخزن بر عهده خود کاربران است.

نویسنده هیچ‌گونه زیرساخت VPN را ارائه، مدیریت یا کنترل نمی‌کند و در قبال ترافیک شبکه، سوءاستفاده، حوادث امنیتی، قطعی سرویس، از دست رفتن اطلاعات یا پیامدهای ناشی از استفاده از این مستندات مسئولیتی نمی‌پذیرد.

هیچ تضمینی در خصوص دسترس‌پذیری، عملکرد، ناشناس‌ماندن، حریم خصوصی یا سازگاری ارائه نمی‌شود.

کاربران موظف‌اند قوانین قابل اجرا و شرایط استفاده سرویس‌های مورد استفاده خود را رعایت کنند.

استفاده از این روش کاملاً با مسئولیت خود کاربر است.

---
