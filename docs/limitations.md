[فارسی — رفتن به نسخه فارسی](#limitations-persian)

# Limitations

## 1. Platform support

Not every device can act as an exit node. Hosting support depends on the operating system, Tailscale client, device configuration, and current platform support.

A device that can use an exit node is not necessarily capable of hosting one.

## 2. Gateway availability

The gateway must be powered on, connected to the internet, and running Tailscale. Sleep, shutdown, network outages, or software failures can interrupt service.

## 3. Network restrictions

Some networks restrict UDP, use restrictive NAT, or block certain connection paths. Tailscale may use relay paths when direct connectivity is unavailable. Relay use can affect throughput and latency.

## 4. Performance

Performance depends on:

- Gateway CPU and memory.
- Gateway internet upload speed.
- Client internet connection.
- Network distance and routing.
- Direct versus relayed connectivity.
- Congestion and packet loss.
- Firewall and operating-system configuration.

A faster VPS plan does not automatically guarantee a faster route.

## 5. Application behavior

Applications may behave differently depending on DNS, IPv4/IPv6, local-network access, proxy settings, and operating-system networking behavior.

Test the actual applications you need rather than assuming universal compatibility.

## 6. Privacy and anonymity

An exit node is not a complete anonymity system. It does not guarantee that websites, applications, accounts, or network providers cannot identify or track users.

## 7. Provider and policy dependency

Tailscale and hosting providers may change features, interfaces, limits, terms, or availability. This documentation may need updates when those changes occur.

## 8. No service guarantee

MeshGate does not provide hosting, uptime guarantees, support contracts, bandwidth guarantees, or a managed VPN service.

---

<a id="limitations-persian"></a>
## نسخه فارسی — محدودیت‌ها

[English — بازگشت به نسخه انگلیسی](#limitations)

## ۱. پشتیبانی پلتفرم

همه دستگاه‌ها نمی‌توانند به‌عنوان Exit Node عمل کنند. پشتیبانی از میزبانی به سیستم‌عامل، کلاینت Tailscale، پیکربندی دستگاه و پشتیبانی فعلی پلتفرم بستگی دارد.

دستگاهی که می‌تواند از Exit Node استفاده کند، لزوماً قابلیت میزبانی Exit Node را ندارد.

## ۲. در دسترس بودن دروازه

دروازه باید روشن، متصل به اینترنت و دارای Tailscale فعال باشد. حالت Sleep، خاموش شدن، قطعی شبکه یا خرابی نرم‌افزار می‌تواند سرویس را مختل کند.

## ۳. محدودیت‌های شبکه

برخی شبکه‌ها UDP را محدود می‌کنند، از NAT محدودکننده استفاده می‌کنند یا بعضی مسیرهای اتصال را مسدود می‌کنند. در صورت در دسترس نبودن اتصال مستقیم، Tailscale ممکن است از مسیرهای رله‌شده استفاده کند. استفاده از رله می‌تواند بر سرعت و تأخیر تأثیر بگذارد.

## ۴. عملکرد

عملکرد به عوامل زیر بستگی دارد:

- پردازنده و حافظه دروازه.
- سرعت آپلود اینترنت دروازه.
- اتصال اینترنت کلاینت.
- فاصله و مسیریابی شبکه.
- اتصال مستقیم یا رله‌شده.
- ازدحام و از دست رفتن بسته‌ها.
- تنظیمات فایروال و سیستم‌عامل.

استفاده از VPS با پلن سریع‌تر به‌تنهایی مسیر سریع‌تر را تضمین نمی‌کند.

## ۵. رفتار برنامه‌ها

رفتار برنامه‌ها ممکن است بر اساس DNS، IPv4 و IPv6، دسترسی شبکه محلی، تنظیمات پراکسی و رفتار شبکه‌ای سیستم‌عامل متفاوت باشد.

به‌جای فرض سازگاری کامل، برنامه‌هایی را که واقعاً نیاز دارید آزمایش کنید.

## ۶. حریم خصوصی و ناشناس‌ماندن

Exit Node یک سیستم کامل ناشناس‌ماندن نیست. این روش تضمین نمی‌کند که وب‌سایت‌ها، برنامه‌ها، حساب‌ها یا ارائه‌دهندگان شبکه نتوانند کاربران را شناسایی یا ردیابی کنند.

## ۷. وابستگی به ارائه‌دهندگان و سیاست‌ها

Tailscale و ارائه‌دهندگان میزبانی ممکن است قابلیت‌ها، رابط‌ها، محدودیت‌ها، شرایط استفاده یا دسترس‌پذیری را تغییر دهند. در صورت چنین تغییراتی، این مستندات نیز ممکن است به‌روزرسانی شوند.

## ۸. نبود تضمین سرویس

MeshGate میزبانی، تضمین آپ‌تایم، قرارداد پشتیبانی، تضمین پهنای باند یا سرویس VPN مدیریت‌شده ارائه نمی‌کند.

---
