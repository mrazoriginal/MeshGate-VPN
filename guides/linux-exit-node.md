[فارسی — رفتن به نسخه فارسی](#linux-guide-persian)

# Linux Exit Node Guide

## 1. Purpose

This guide explains how to configure a compatible Linux machine or server as a MeshGate exit node.

Commands below are intended for Linux systems using `systemd` and a `/etc/sysctl.d` directory. Other distributions may require adjustments.

## 2. Requirements

- A supported Linux distribution.
- Administrative access through `sudo`.
- Tailscale installed.
- A working internet connection.
- Permission to approve exit-node routing in the tailnet.

## 3. Install Tailscale

Follow the official instructions for your distribution:

https://tailscale.com/download

For supported distributions, the official installation script is:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

Review installation instructions for your distribution before running commands.

## 4. Enable IP forwarding

Linux must forward IP traffic to act as an exit node.

Create a persistent configuration:

```bash
sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
```

Apply the configuration:

```bash
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

Verify IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Expected value:

```text
net.ipv4.ip_forward = 1
```

IPv6 forwarding is included above. If you do not intend to route IPv6, review your IPv6 configuration and firewall policy rather than enabling it without a reason.

## 5. Advertise the exit node

Run:

```bash
sudo tailscale set --advertise-exit-node
```

If this is a new installation and the device has not yet been authenticated, complete the sign-in process first.

Avoid replacing an existing `tailscale up` configuration without reviewing its current options.

## 6. Approve the exit node

1. Open the [Tailscale Machines admin page](https://login.tailscale.com/admin/machines).
2. Locate the Linux device.
3. Review its exit-node status.
4. Approve exit-node routing if required.
5. Confirm that the tailnet policy permits the intended clients to use it.

## 7. Firewall considerations

There may be two separate firewall layers:

- The Linux host firewall.
- The cloud provider's network firewall, if the machine is hosted on a VPS.

Do not assume that changing one changes the other.

Tailscale generally needs outbound connectivity to its coordination and relay infrastructure. Direct peer connectivity commonly benefits from allowing inbound UDP on port `41641`, subject to the configured Tailscale port and network environment.

For a VPS, review the [official Tailscale firewall-port documentation](https://tailscale.com/kb/1082/firewall-ports).

Do not open broad inbound access to unrelated services. Do not disable the firewall as a general fix.

## 8. Select the exit node on a Linux client

Find the gateway's Tailscale IP address using:

```bash
tailscale status
```

Select it:

```bash
sudo tailscale set --exit-node=<exit-node-ip>
```

To allow access to the client's local network while using the exit node:

```bash
sudo tailscale set --exit-node=<exit-node-ip> --exit-node-allow-lan-access=true
```

Replace `<exit-node-ip>` with the actual Tailscale IP address.

To stop using the exit node:

```bash
sudo tailscale set --exit-node=
```

## 9. Verify

- Confirm the exit node is approved.
- Confirm the client selected it.
- Check the client's public IP address.
- Test DNS resolution and required applications.
- Check `tailscale status` for connectivity information.

---

<a id="linux-guide-persian"></a>
## نسخه فارسی — راه‌اندازی Exit Node در Linux

[English — بازگشت به نسخه انگلیسی](#linux-exit-node-guide)

## ۱. هدف

این راهنما نحوه پیکربندی یک رایانه یا سرور سازگار با Linux به‌عنوان Exit Node در MeshGate را توضیح می‌دهد.

دستورهای زیر برای سیستم‌های Linux مبتنی بر `systemd` و دارای پوشه `/etc/sysctl.d` در نظر گرفته شده‌اند. سایر توزیع‌ها ممکن است به تغییراتی نیاز داشته باشند.

## ۲. پیش‌نیازها

- توزیع پشتیبانی‌شده Linux.
- دسترسی مدیریتی از طریق `sudo`.
- نصب Tailscale.
- اتصال اینترنت فعال.
- مجوز تأیید مسیریابی Exit Node در tailnet.

## ۳. نصب Tailscale

دستورالعمل رسمی مربوط به توزیع خود را دنبال کنید:

https://tailscale.com/download

برای توزیع‌های پشتیبانی‌شده، اسکریپت نصب رسمی به شکل زیر است:

```bash
curl -fsSL https://tailscale.com/install.sh | sh
```

پیش از اجرای دستورها، دستورالعمل نصب مخصوص توزیع خود را بررسی کنید.

## ۴. فعال کردن IP forwarding

برای اینکه Linux بتواند به‌عنوان Exit Node عمل کند، باید ترافیک IP را مسیریابی کند.

یک تنظیم پایدار ایجاد کنید:

```bash
sudo tee /etc/sysctl.d/99-tailscale.conf >/dev/null <<'EOF'
net.ipv4.ip_forward = 1
net.ipv6.conf.all.forwarding = 1
EOF
```

تنظیمات را اعمال کنید:

```bash
sudo sysctl -p /etc/sysctl.d/99-tailscale.conf
```

وضعیت IPv4 forwarding را بررسی کنید:

```bash
sysctl net.ipv4.ip_forward
```

مقدار مورد انتظار:

```text
net.ipv4.ip_forward = 1
```

در دستور بالا IPv6 forwarding نیز فعال شده است. اگر قصد مسیریابی IPv6 ندارید، به‌جای فعال کردن بی‌دلیل آن، تنظیمات IPv6 و سیاست فایروال خود را بررسی کنید.

## ۵. اعلام Exit Node

دستور زیر را اجرا کنید:

```bash
sudo tailscale set --advertise-exit-node
```

اگر نصب جدید است و دستگاه هنوز احراز هویت نشده، ابتدا فرایند ورود را کامل کنید.

بدون بررسی گزینه‌های پیکربندی فعلی، تنظیمات موجود `tailscale up` را جایگزین نکنید.

## ۶. تأیید Exit Node

۱. صفحه [مدیریت دستگاه‌های Tailscale](https://login.tailscale.com/admin/machines) را باز کنید.  
۲. دستگاه Linux را پیدا کنید.  
۳. وضعیت Exit Node آن را بررسی کنید.  
۴. در صورت نیاز، مسیریابی Exit Node را تأیید کنید.  
۵. مطمئن شوید سیاست tailnet اجازه استفاده کلاینت‌های موردنظر را می‌دهد.

## ۷. ملاحظات فایروال

ممکن است دو لایه فایروال جداگانه وجود داشته باشد:

- فایروال خود سیستم‌عامل Linux.
- فایروال شبکه ارائه‌دهنده ابری، در صورتی که دستگاه روی VPS قرار دارد.

فرض نکنید تغییر یکی، دیگری را نیز تغییر می‌دهد.

Tailscale معمولاً به ارتباط خروجی با زیرساخت هماهنگی و رله خود نیاز دارد. برای اتصال مستقیم همتا به همتا، باز بودن UDP ورودی روی پورت `41641` می‌تواند مفید باشد؛ البته این موضوع به پورت پیکربندی‌شده Tailscale و شرایط شبکه بستگی دارد.

برای VPS، [مستندات رسمی پورت‌های فایروال Tailscale](https://tailscale.com/kb/1082/firewall-ports) را بررسی کنید.

دسترسی ورودی گسترده به سرویس‌های غیرمرتبط باز نکنید. غیرفعال کردن فایروال نیز راه‌حل عمومی مناسبی نیست.

## ۸. انتخاب Exit Node در کلاینت Linux

آدرس Tailscale دروازه را با دستور زیر پیدا کنید:

```bash
tailscale status
```

آن را انتخاب کنید:

```bash
sudo tailscale set --exit-node=<exit-node-ip>
```

برای حفظ دسترسی به شبکه محلی کلاینت هنگام استفاده از Exit Node:

```bash
sudo tailscale set --exit-node=<exit-node-ip> --exit-node-allow-lan-access=true
```

عبارت `<exit-node-ip>` را با آدرس واقعی Tailscale جایگزین کنید.

برای توقف استفاده از Exit Node:

```bash
sudo tailscale set --exit-node=
```

## ۹. بررسی عملکرد

- تأیید شدن Exit Node را بررسی کنید.
- مطمئن شوید کلاینت آن را انتخاب کرده است.
- IP عمومی کلاینت را بررسی کنید.
- DNS و برنامه‌های موردنیاز را آزمایش کنید.
- اطلاعات اتصال را با `tailscale status` بررسی کنید.

---
