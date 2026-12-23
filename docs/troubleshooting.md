[فارسی — رفتن به نسخه فارسی](#troubleshooting-persian)

# Troubleshooting

## 1. Start with basic checks

Before changing firewall rules or system configuration:

1. Confirm that the gateway is powered on.
2. Confirm that the gateway has internet access.
3. Confirm that Tailscale is running on both devices.
4. Confirm that both devices are in the intended tailnet.
5. Confirm that the exit node has been approved.
6. Confirm that the client has selected the correct exit node.

## 2. Common problems

| Symptom | Possible cause | First check |
|---|---|---|
| Exit node is not listed | Not advertised, not approved, or access policy blocks it | Gateway status and admin console |
| Client cannot connect | Tailnet connectivity or network restrictions | Tailscale status on both devices |
| Public IP does not change | Client did not select the exit node | Client exit-node setting |
| Internet stops after selection | Gateway routing, firewall, DNS, or upstream connectivity issue | Disable exit node and test gateway |
| Slow connection | Relay path, weak upload, distance, congestion | Connection type and gateway upload |
| Some apps fail | DNS, IPv6, UDP behavior, proxy, or app-specific restrictions | Test DNS and individual apps |
| Local devices unreachable | Local-network access not enabled or local routing conflict | Client LAN-access setting |
| Gateway disappears | Sleep, shutdown, internet loss, Tailscale stopped | Gateway power and service status |

## 3. Linux checks

Check Tailscale status:

```bash
tailscale status
```

Check IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

Check IPv6 forwarding:

```bash
sysctl net.ipv6.conf.all.forwarding
```

Check UFW status, if UFW is used:

```bash
sudo ufw status verbose
```

Do not apply random firewall rules copied from unrelated systems. Identify which firewall layer is responsible first.

## 4. Windows checks

- Confirm that Tailscale is running.
- Confirm the gateway has not entered sleep.
- Confirm the exit-node option is still enabled.
- Review the Windows network profile and firewall behavior.
- Check whether a third-party firewall or endpoint security product is interfering.
- Restarting Tailscale or Windows can be a diagnostic step, but identify the underlying cause before treating it as a permanent fix.

## 5. Distinguish direct and relayed connectivity

A relay connection is not automatically a failure. It can provide connectivity when a direct path cannot be established.

If performance is poor:

- Check the connection type.
- Check gateway upload speed.
- Check latency and packet loss.
- Compare behavior from another client network.
- Review the official [connection-types documentation](https://tailscale.com/kb/1257/connection-types).

## 6. Safe troubleshooting rules

- Do not disable the firewall permanently.
- Do not expose administrative ports without a clear need.
- Do not delete network configuration without a backup.
- Change one variable at a time.
- Record the original setting before modifying it.
- Revert changes that make connectivity worse.

---

<a id="troubleshooting-persian"></a>
## نسخه فارسی — عیب‌یابی

[English — بازگشت به نسخه انگلیسی](#troubleshooting)

## ۱. بررسی‌های اولیه

پیش از تغییر قوانین فایروال یا تنظیمات سیستم:

۱. مطمئن شوید دروازه روشن است.  
۲. مطمئن شوید دروازه به اینترنت دسترسی دارد.  
۳. بررسی کنید Tailscale روی هر دو دستگاه در حال اجرا است.  
۴. مطمئن شوید هر دو دستگاه عضو tailnet موردنظر هستند.  
۵. تأیید شدن Exit Node را بررسی کنید.  
۶. مطمئن شوید کلاینت Exit Node صحیح را انتخاب کرده است.

## ۲. مشکلات رایج

| نشانه | علت احتمالی | اولین بررسی |
|---|---|---|
| Exit Node در فهرست نیست | اعلام نشده، تأیید نشده یا سیاست دسترسی مانع است | وضعیت دروازه و پنل مدیریت |
| کلاینت متصل نمی‌شود | مشکل اتصال tailnet یا محدودیت شبکه | وضعیت Tailscale در هر دو دستگاه |
| IP عمومی تغییر نمی‌کند | کلاینت Exit Node را انتخاب نکرده است | تنظیم Exit Node کلاینت |
| پس از انتخاب، اینترنت قطع می‌شود | مشکل مسیریابی دروازه، فایروال، DNS یا اینترنت بالادستی | غیرفعال کردن Exit Node و آزمایش دروازه |
| اتصال کند است | مسیر رله، آپلود ضعیف، فاصله یا ازدحام | نوع اتصال و سرعت آپلود دروازه |
| برخی برنامه‌ها کار نمی‌کنند | DNS، IPv6، رفتار UDP، پراکسی یا محدودیت برنامه | آزمایش DNS و برنامه‌ها به‌صورت جداگانه |
| دستگاه‌های محلی در دسترس نیستند | دسترسی شبکه محلی فعال نیست یا تداخل مسیریابی وجود دارد | تنظیم دسترسی LAN کلاینت |
| دروازه ناپدید می‌شود | Sleep، خاموشی، قطع اینترنت یا توقف Tailscale | برق و وضعیت سرویس دروازه |

## ۳. بررسی‌های Linux

وضعیت Tailscale:

```bash
tailscale status
```

بررسی IPv4 forwarding:

```bash
sysctl net.ipv4.ip_forward
```

بررسی IPv6 forwarding:

```bash
sysctl net.ipv6.conf.all.forwarding
```

بررسی وضعیت UFW، در صورت استفاده:

```bash
sudo ufw status verbose
```

قوانین تصادفی فایروال را که از سیستم‌های نامرتبط کپی شده‌اند اجرا نکنید. ابتدا مشخص کنید کدام لایه فایروال مسئول مشکل است.

## ۴. بررسی‌های Windows

- مطمئن شوید Tailscale در حال اجرا است.
- بررسی کنید دروازه وارد حالت Sleep نشده باشد.
- فعال بودن گزینه Exit Node را بررسی کنید.
- پروفایل شبکه Windows و رفتار فایروال را بررسی کنید.
- بررسی کنید فایروال شخص ثالث یا نرم‌افزار امنیتی با اتصال تداخل نداشته باشد.
- راه‌اندازی مجدد Tailscale یا Windows می‌تواند یک اقدام تشخیصی باشد؛ اما پیش از دائمی تلقی کردن آن، علت اصلی را پیدا کنید.

## ۵. تفاوت اتصال مستقیم و رله‌شده

اتصال رله‌شده به‌خودی‌خود به معنای خرابی نیست. این اتصال زمانی می‌تواند ارتباط را فراهم کند که مسیر مستقیم قابل برقراری نباشد.

اگر عملکرد ضعیف است:

- نوع اتصال را بررسی کنید.
- سرعت آپلود دروازه را بررسی کنید.
- تأخیر و از دست رفتن بسته‌ها را بررسی کنید.
- رفتار اتصال را از یک شبکه کلاینت دیگر مقایسه کنید.
- [مستندات رسمی انواع اتصال](https://tailscale.com/kb/1257/connection-types) را مطالعه کنید.

## ۶. اصول ایمن عیب‌یابی

- فایروال را به‌صورت دائمی غیرفعال نکنید.
- بدون نیاز روشن، پورت‌های مدیریتی را در معرض اینترنت قرار ندهید.
- بدون تهیه نسخه پشتیبان، تنظیمات شبکه را حذف نکنید.
- در هر مرحله فقط یک متغیر را تغییر دهید.
- پیش از تغییر، تنظیم اولیه را ثبت کنید.
- تغییراتی را که اتصال را بدتر می‌کنند به حالت قبل برگردانید.

---
