[فارسی — رفتن به نسخه فارسی](#how-it-works-persian)

# How MeshGate Works

## 1. Device enrollment

Install Tailscale on the gateway and client devices. Authenticate each device into the intended tailnet.

Official resources:

- [Download Tailscale](https://tailscale.com/download)
- [Tailscale login](https://login.tailscale.com/)

## 2. Exit-node advertisement

The gateway device advertises that it can act as an exit node.

The exact procedure depends on the operating system. Linux requires IP forwarding to be enabled. Windows provides an exit-node option in the Tailscale client.

## 3. Administrative approval

The tailnet administrator reviews and approves the device as an exit node when required.

The administrator must also ensure that the tailnet's access policy permits the intended clients to use internet routing through the exit node.

## 4. Client selection

The client device selects the approved exit node in its Tailscale interface.

This is a per-device choice. Other devices in the tailnet do not automatically begin using the same gateway.

## 5. Traffic routing

When the exit node is active, the client's internet traffic is routed through the selected gateway, subject to the platform's behavior and network policy.

The destination websites and services generally see the gateway's public internet address as the source address for routed traffic.

## 6. Connection paths

Tailscale may use:

- **Direct connections:** Devices communicate directly, commonly using UDP.
- **DERP relays:** Traffic is relayed when a direct connection cannot be established.
- **Peer relays:** A suitable device in the tailnet may relay traffic.

These connection types remain end-to-end encrypted with WireGuard. Direct connections generally provide better latency and throughput, but relay paths can preserve connectivity when direct paths are unavailable.

## 7. Verification

After selecting the exit node:

1. Check that the Tailscale client shows the intended exit node as active.
2. Open a trusted public-IP checking service.
3. Confirm that the displayed public IP corresponds to the gateway's internet connection.
4. Test the applications and services you actually intend to use.
5. Check local-network access separately if it is required.

A successful Tailscale connection alone does not prove that all internet traffic is using the exit node.

---

<a id="how-it-works-persian"></a>
## نسخه فارسی — MeshGate چگونه کار می‌کند؟

[English — بازگشت به نسخه انگلیسی](#how-meshgate-works)

## ۱. افزودن دستگاه‌ها به شبکه

Tailscale را روی دستگاه دروازه و دستگاه‌های کلاینت نصب کنید. هر دستگاه را با حساب موردنظر وارد tailnet کنید.

منابع رسمی:

- [دریافت Tailscale](https://tailscale.com/download)
- [ورود به Tailscale](https://login.tailscale.com/)

## ۲. اعلام قابلیت Exit Node

دستگاه دروازه اعلام می‌کند که می‌تواند به‌عنوان Exit Node عمل کند.

روش دقیق به سیستم‌عامل بستگی دارد. در Linux باید IP forwarding فعال شود. در Windows گزینه مربوط به Exit Node در رابط کاربری Tailscale قرار دارد.

## ۳. تأیید مدیر شبکه

در صورت نیاز، مدیر tailnet دستگاه را به‌عنوان Exit Node بررسی و تأیید می‌کند.

مدیر همچنین باید مطمئن شود که سیاست دسترسی tailnet به کلاینت‌های موردنظر اجازه استفاده از مسیریابی اینترنت از طریق Exit Node را می‌دهد.

## ۴. انتخاب توسط کلاینت

دستگاه کلاینت، Exit Node تأییدشده را در رابط Tailscale انتخاب می‌کند.

این انتخاب برای هر دستگاه جداگانه انجام می‌شود. سایر دستگاه‌های tailnet به‌صورت خودکار از همان دروازه استفاده نخواهند کرد.

## ۵. مسیریابی ترافیک

پس از فعال شدن Exit Node، ترافیک اینترنت کلاینت از طریق دروازه انتخاب‌شده هدایت می‌شود؛ البته رفتار دقیق به پلتفرم و سیاست شبکه بستگی دارد.

وب‌سایت‌ها و سرویس‌های مقصد معمولاً آدرس عمومی اینترنت دستگاه دروازه را به‌عنوان آدرس مبدأ ترافیک هدایت‌شده مشاهده می‌کنند.

## ۶. مسیرهای اتصال

Tailscale ممکن است از مسیرهای زیر استفاده کند:

- **اتصال مستقیم:** دستگاه‌ها مستقیماً با یکدیگر ارتباط برقرار می‌کنند که معمولاً از UDP استفاده می‌کند.
- **رله DERP:** هنگامی که اتصال مستقیم برقرار نشود، ترافیک از طریق رله منتقل می‌شود.
- **رله همتا:** یک دستگاه مناسب در همان tailnet ممکن است نقش رله را بر عهده بگیرد.

این روش‌های اتصال همچنان با WireGuard به‌صورت سرتاسری رمزنگاری می‌شوند. اتصال مستقیم معمولاً تأخیر کمتر و سرعت بیشتری دارد، اما مسیرهای رله‌شده می‌توانند در شرایطی که اتصال مستقیم ممکن نیست، ارتباط را حفظ کنند.

## ۷. بررسی اتصال

پس از انتخاب Exit Node:

۱. بررسی کنید که کلاینت Tailscale، Exit Node موردنظر را فعال نشان می‌دهد.  
۲. یک سرویس معتبر بررسی IP عمومی باز کنید.  
۳. مطمئن شوید IP نمایش‌داده‌شده با اتصال اینترنت دستگاه دروازه مطابقت دارد.  
۴. برنامه‌ها و سرویس‌هایی را که واقعاً قصد استفاده از آن‌ها را دارید آزمایش کنید.  
۵. در صورت نیاز، دسترسی به شبکه محلی را جداگانه بررسی کنید.

صرفاً موفق بودن اتصال Tailscale ثابت نمی‌کند که تمام ترافیک اینترنت از Exit Node عبور می‌کند.

---
