[فارسی — رفتن به نسخه فارسی](#راهنمای-پیشرفته-راهاندازی-exit-node-روی-vps)

# Advanced VPS Exit Node Setup

## 1. Purpose and scope

This guide explains how to configure a compatible Linux VPS as a Tailscale exit node. A VPS is only one possible gateway; it is not required by MeshGate. The examples use Ubuntu with `systemd` and UFW. Provider firewall interfaces differ, so treat provider-specific screens as examples only.

## 2. Requirements

- A supported Linux distribution (examples below use Ubuntu).
- Administrative access through `sudo`.
- A working internet connection.
- A Tailscale account and access to the intended tailnet.
- Permission to approve and use exit nodes in that tailnet.

Install Tailscale using the official instructions: https://tailscale.com/download

For supported distributions, the official install command is:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## 3. Enable IP forwarding

Create a persistent sysctl configuration:

```bash
sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Verify IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Expected value: `net.ipv4.ip_forward = 1`

IPv6 forwarding is included above. If you do not intend to route IPv6, review your IPv6 configuration and firewall policy rather than enabling it without a reason.

## 4. Firewall layers and ports

A VPS may have two independent firewall layers:

1. The cloud/provider network firewall.
2. The Linux host firewall (for example, UFW).

A rule in one layer does not automatically configure the other. Review the official port guidance: https://tailscale.com/kb/1082/firewall-ports

Most Tailscale installations do not require manually opening firewall ports. If the provider firewall or host firewall is restrictive, these are the relevant connectivity considerations:
- Outbound TCP `443` for coordination and relay-related connectivity.
- Outbound UDP to destination port `3478` for STUN.
- Outbound UDP packets using source port `41641` to any destination port, for direct peer connectivity.
- Inbound UDP destination port `41641` is recommended where possible to improve direct peer connectivity. Confirm the configured Tailscale port if it has been changed.

For UFW, if inbound UDP `41641` is not already allowed:

```bash
sudo ufw allow 41641/udp
sudo ufw reload
sudo ufw status verbose
```

If outbound traffic is restricted, the following UFW rules express the relevant outbound allowances:

```bash
sudo ufw allow out 443/tcp
sudo ufw allow out 3478/udp
sudo ufw allow out proto udp from any port 41641 to any
```

The last rule is about the **source** UDP port `41641`; it is not equivalent to allowing outbound traffic to destination port `41641`. Do not add broad inbound rules for unrelated services. Do not disable the firewall as a general troubleshooting step.

## 5. Advertise the VPS as an exit node

Authenticate the VPS to the intended tailnet first. If it has not been authenticated yet, run `sudo tailscale up` and complete the login flow. Then advertise exit-node capability:

```bash
sudo tailscale set --advertise-exit-node
```

If Tailscale is already configured, review the existing options before running `tailscale up`; do not unintentionally replace other settings. Use the appropriate `tailscale set` workflow when changing only an existing setting.

## 6. Approve and authorize it

1. Open https://login.tailscale.com/admin/machines
2. Locate the VPS.
3. Review and approve its exit-node routing capability if approval is required.
4. Review the tailnet access policy. It must permit the intended users/devices to use the exit node (including the relevant internet-routing permissions, such as `autogroup:internet`, where applicable).

Advertising an exit node does not automatically authorize every tailnet device to use it.

## 7. Select it on clients

On a supported client, open Tailscale and select the approved VPS under **Exit Node**. On Windows and Android, use the app interface. On Linux, the CLI can be used:

```bash
sudo tailscale set --exit-node=<exit-node-ip>
```

Replace `<exit-node-ip>` with the VPS's Tailscale IP address. To stop using the exit node:

```bash
sudo tailscale set --exit-node=
```

Allow LAN access only if you need to reach the client device's local network while the exit node is active.

## 8. Verify the route

- Confirm the client shows the intended exit node as selected.
- Check the client's public IP address and compare it with the VPS's public egress address.
- Test DNS and the applications you need.
- Check local-network access separately if enabled.
- Use `tailscale status` on Linux to inspect connectivity.

A connected tailnet does not by itself prove that the client is routing internet traffic through the exit node.

## 9. Direct and relayed paths

Tailscale uses WireGuard-encrypted traffic and can establish direct peer connections or use DERP relays when direct connectivity is unavailable. Direct connectivity commonly uses UDP and generally offers lower latency; relay paths can preserve connectivity through restrictive networks. Application traffic is not limited to UDP. See https://tailscale.com/kb/1257/connection-types

## 10. Troubleshooting and operational notes

| Symptom | First checks |
|---|---|
| VPS not listed as an exit node | Advertisement state, admin approval, tailnet policy |
| Client selects it but public IP does not change | Client selection, policy, route verification |
| Direct connection not established | Provider firewall and host firewall; UDP `41641` |
| Connection works but is slow | Direct versus DERP path, VPS upload capacity, latency |
| Internet stops after selection | Disable exit node and test VPS's normal internet route; review forwarding and firewall rules |

Keep the VPS updated, restrict administrative access, protect the Tailscale account, and avoid exposing SSH or management interfaces broadly. The gateway must remain online for clients to use it.

---

<a id="راهنمای-پیشرفته-راهاندازی-exit-node-روی-vps"></a>
## نسخه فارسی — راه‌اندازی پیشرفته Exit Node روی VPS

[English — بازگشت به نسخه انگلیسی](#advanced-vps-exit-node-setup)

## ۱. هدف و محدوده

این راهنما نحوه پیکربندی یک VPS سازگار با Linux به‌عنوان Exit Node در Tailscale را توضیح می‌دهد. VPS فقط یکی از گزینه‌های ممکن برای دروازه است و استفاده از آن برای MeshGate الزامی نیست. مثال‌ها از Ubuntu، مبتنی بر `systemd` و UFW استفاده می‌کنند. رابط فایروال ارائه‌دهندگان متفاوت است؛ بنابراین صفحات مخصوص ارائه‌دهنده صرفاً مثال محسوب می‌شوند.

## ۲. پیش‌نیازها

- توزیع پشتیبانی‌شده Linux (مثال‌های زیر از Ubuntu استفاده می‌کنند).
- دسترسی مدیریتی از طریق `sudo`.
- اتصال اینترنت فعال.
- حساب Tailscale و دسترسی به tailnet موردنظر.
- مجوز تأیید و استفاده از Exit Node در آن tailnet.

Tailscale را طبق دستورالعمل رسمی نصب کنید: https://tailscale.com/download

برای توزیع‌های پشتیبانی‌شده، دستور نصب رسمی:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

## ۳. فعال کردن IP forwarding

یک پیکربندی پایدار sysctl ایجاد کنید:

```bash
sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

IPv4 forwarding را بررسی کنید:

```bash
sysctl net.ipv4.ip_forward
```

مقدار مورد انتظار: `net.ipv4.ip_forward = 1`

در تنظیم بالا IPv6 forwarding نیز فعال شده است. اگر قصد مسیریابی IPv6 ندارید، به‌جای فعال‌سازی بی‌دلیل آن، تنظیمات IPv6 و سیاست فایروال خود را بررسی کنید.

## ۴. لایه‌های فایروال و پورت‌ها

یک VPS ممکن است دو لایه مستقل فایروال داشته باشد:

۱. فایروال شبکه ارائه‌دهنده ابری.  
۲. فایروال میزبان Linux (برای مثال UFW).

قانونی که در یکی اضافه می‌شود، دیگری را به‌صورت خودکار پیکربندی نمی‌کند. راهنمای رسمی پورت‌ها را بررسی کنید: https://tailscale.com/kb/1082/firewall-ports

ملاحظات معمول اتصال:
- TCP خروجی `443` برای ارتباط با زیرساخت هماهنگی و رله.
- UDP خروجی به پورت مقصد `3478` برای STUN.
- بسته‌های UDP خروجی با پورت مبدأ `41641` به هر پورت مقصد، برای اتصال مستقیم همتا به همتا.
- UDP ورودی به پورت مقصد `41641` در صورت امکان توصیه می‌شود تا برقراری اتصال مستقیم بهبود یابد. اگر پورت Tailscale تغییر کرده است، پورت پیکربندی‌شده را بررسی کنید.

برای UFW، اگر UDP ورودی `41641` از قبل مجاز نیست:

```bash
sudo ufw allow 41641/udp
sudo ufw reload
sudo ufw status verbose
```

در بیشتر نصب‌های Tailscale نیازی به باز کردن دستی پورت‌های فایروال نیست. اگر فایروال ارائه‌دهنده یا فایروال میزبان محدودکننده است، موارد زیر برای اتصال مرتبط هستند:

```bash
sudo ufw allow out 443/tcp
sudo ufw allow out 3478/udp
sudo ufw allow out proto udp from any port 41641 to any
```

قانون آخر مربوط به **پورت مبدأ** UDP یعنی `41641` است؛ این قانون معادل اجازه دادن به ترافیک خروجی به پورت مقصد `41641` نیست. برای سرویس‌های نامرتبط، قوانین ورودی گسترده اضافه نکنید. غیرفعال کردن فایروال نیز راه‌حل عمومی عیب‌یابی نیست.

## ۵. اعلام VPS به‌عنوان Exit Node

ابتدا VPS را به tailnet موردنظر احراز هویت کنید. اگر هنوز احراز هویت نشده است، دستور `sudo tailscale up` را اجرا کرده و مراحل ورود را تکمیل کنید. سپس قابلیت Exit Node را اعلام کنید:

```bash
sudo tailscale set --advertise-exit-node
```

اگر Tailscale از قبل پیکربندی شده است، پیش از اجرای `tailscale up` گزینه‌های فعلی را بررسی کنید تا تنظیمات دیگر ناخواسته جایگزین نشوند. هنگام تغییر تنها یک تنظیم موجود، از روش مناسب `tailscale set` استفاده کنید.

## ۶. تأیید و اعطای دسترسی

۱. صفحه https://login.tailscale.com/admin/machines را باز کنید.  
۲. VPS را پیدا کنید.  
۳. در صورت نیاز، قابلیت مسیریابی Exit Node آن را بررسی و تأیید کنید.  
۴. سیاست دسترسی tailnet را بررسی کنید. این سیاست باید به کاربران و دستگاه‌های موردنظر اجازه استفاده از Exit Node را بدهد (از جمله مجوزهای لازم برای مسیریابی اینترنت، مانند `autogroup:internet` در موارد مرتبط).

اعلام Exit Node به‌معنای مجاز بودن خودکار همه دستگاه‌های tailnet برای استفاده از آن نیست.

## ۷. انتخاب Exit Node در کلاینت‌ها

در یک کلاینت پشتیبانی‌شده، Tailscale را باز کنید و VPS تأییدشده را در بخش **Exit Node** انتخاب کنید. در Windows و Android از رابط برنامه استفاده کنید. در Linux می‌توان از خط فرمان استفاده کرد:

```bash
sudo tailscale set --exit-node=<exit-node-ip>
```

عبارت `<exit-node-ip>` را با آدرس Tailscale مربوط به VPS جایگزین کنید. برای توقف استفاده از Exit Node:

```bash
sudo tailscale set --exit-node=
```

دسترسی LAN را فقط زمانی فعال کنید که هنگام فعال بودن Exit Node به شبکه محلی دستگاه کلاینت نیاز دارید.

## ۸. بررسی مسیر

- مطمئن شوید کلاینت Exit Node موردنظر را انتخاب‌شده نشان می‌دهد.
- IP عمومی کلاینت را بررسی و با آدرس خروجی عمومی VPS مقایسه کنید.
- DNS و برنامه‌های موردنیاز را آزمایش کنید.
- در صورت فعال بودن، دسترسی به شبکه محلی را جداگانه بررسی کنید.
- برای بررسی اتصال در Linux از `tailscale status` استفاده کنید.

صرفاً متصل بودن به tailnet ثابت نمی‌کند که کلاینت ترافیک اینترنت را از طریق Exit Node هدایت می‌کند.

## ۹. مسیر مستقیم و رله‌شده

Tailscale از ترافیک رمزنگاری‌شده WireGuard استفاده می‌کند و می‌تواند اتصال مستقیم همتا به همتا برقرار کند یا در صورت در دسترس نبودن مسیر مستقیم از رله‌های DERP استفاده کند. اتصال مستقیم معمولاً از UDP استفاده می‌کند و اغلب تأخیر کمتری دارد؛ مسیرهای رله‌شده می‌توانند در شبکه‌های محدودکننده اتصال را حفظ کنند. ترافیک برنامه‌ها محدود به UDP نیست. به https://tailscale.com/kb/1257/connection-types مراجعه کنید.

## ۱۰. عیب‌یابی و نکات عملیاتی

| نشانه | اولین موارد قابل بررسی |
|---|---|
| VPS در فهرست Exit Node نیست | وضعیت اعلام، تأیید مدیر و سیاست tailnet |
| کلاینت آن را انتخاب می‌کند اما IP عمومی تغییر نمی‌کند | انتخاب کلاینت، سیاست دسترسی و بررسی مسیر |
| اتصال مستقیم برقرار نمی‌شود | فایروال ارائه‌دهنده و میزبان؛ UDP `41641` |
| اتصال برقرار است اما کند است | مسیر مستقیم یا DERP، ظرفیت آپلود VPS و تأخیر |
| پس از انتخاب، اینترنت قطع می‌شود | غیرفعال کردن Exit Node و آزمایش اینترنت عادی VPS؛ بررسی forwarding و قوانین فایروال |

VPS را به‌روز نگه دارید، دسترسی مدیریتی را محدود کنید، از حساب Tailscale محافظت کنید و رابط‌های SSH یا مدیریت را بی‌دلیل در معرض اینترنت قرار ندهید. برای استفاده کلاینت‌ها، دروازه باید آنلاین باقی بماند.
