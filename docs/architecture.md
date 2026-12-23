[فارسی — رفتن به نسخه فارسی](#architecture-persian)

# MeshGate Architecture

## 1. Overview

MeshGate describes a network arrangement in which one compatible device acts as an internet gateway for other devices in the same Tailscale network.

The arrangement has three logical parts:

1. **Gateway:** The device that advertises and provides exit-node functionality.
2. **Client:** The device that selects and routes its internet traffic through the gateway.
3. **Tailscale network:** The coordination and encrypted connectivity layer connecting the devices.

## 2. Supported gateway examples

Potential gateway devices include:

- A compatible Windows computer.
- A compatible Linux computer or server.
- A compatible VPS.

A VPS is not mandatory. The gateway must remain powered on, connected to the internet, and able to forward traffic.

## 3. Client examples

Client devices may include supported:

- Windows computers.
- Linux computers.
- Android devices.
- iPhones and iPads.

The available features and interface differ by platform and Tailscale version.

## 4. Logical topology

```text
                 Internet
                    |
          Gateway device / Exit Node
                    |
             Tailscale connection
                    |
          Encrypted WireGuard traffic
                    |
          Client device(s)
                    |
              Internet traffic
```

The diagram is conceptual. The actual network path may be direct or relayed.

## 5. Device roles

A gateway and a client are different roles, but a device may be capable of performing both roles.

A device configured as an exit node does not automatically force every tailnet device to use it. Each client must select the exit node, and the tailnet must permit its use.

## 6. Network policy

The tailnet owner or administrator controls which devices and users may use an exit node. A device being visible in the tailnet does not necessarily mean every user is authorized to route internet traffic through it.

## 7. Design principles

- Use existing, supported Tailscale functionality.
- Keep gateway and client responsibilities clear.
- Avoid exposing unnecessary services to the public internet.
- Use least-privilege access policies.
- Verify the actual route instead of assuming it is active.
- Keep platform-specific instructions separate.

---

<a id="architecture-persian"></a>
## نسخه فارسی — معماری MeshGate

[English — بازگشت به نسخه انگلیسی](#meshgate-architecture)

## ۱. نمای کلی

MeshGate یک ساختار شبکه را توضیح می‌دهد که در آن یک دستگاه سازگار، به‌عنوان دروازه اینترنت برای سایر دستگاه‌های موجود در همان شبکه Tailscale عمل می‌کند.

این ساختار سه بخش منطقی دارد:

۱. **Gateway:** دستگاهی که قابلیت Exit Node را اعلام کرده و ارائه می‌کند.  
۲. **Client:** دستگاهی که Exit Node را انتخاب کرده و ترافیک اینترنت خود را از طریق آن هدایت می‌کند.  
۳. **شبکه Tailscale:** لایه هماهنگی و ارتباط رمزنگاری‌شده میان دستگاه‌ها.

## ۲. نمونه دستگاه‌های دروازه

دستگاه‌های احتمالی دروازه عبارت‌اند از:

- رایانه سازگار با Windows.
- رایانه یا سرور سازگار با Linux.
- یک VPS سازگار.

استفاده از VPS اجباری نیست. دستگاه دروازه باید روشن، متصل به اینترنت و قادر به انتقال ترافیک باشد.

## ۳. نمونه دستگاه‌های کلاینت

دستگاه‌های کلاینت می‌توانند شامل موارد پشتیبانی‌شده زیر باشند:

- رایانه‌های Windows.
- رایانه‌های Linux.
- دستگاه‌های Android.
- آیفون و آیپد.

قابلیت‌ها و رابط کاربری بر اساس پلتفرم و نسخه Tailscale متفاوت است.

## ۴. ساختار منطقی شبکه

```text
                 اینترنت
                    |
          دستگاه دروازه / Exit Node
                    |
             اتصال Tailscale
                    |
        ترافیک رمزنگاری‌شده WireGuard
                    |
             دستگاه یا دستگاه‌های کلاینت
                    |
              ترافیک اینترنت
```

این نمودار مفهومی است. مسیر واقعی شبکه می‌تواند مستقیم یا رله‌شده باشد.

## ۵. نقش دستگاه‌ها

دروازه و کلاینت دو نقش متفاوت هستند، اما یک دستگاه ممکن است قابلیت انجام هر دو نقش را داشته باشد.

پیکربندی یک دستگاه به‌عنوان Exit Node به‌صورت خودکار تمام دستگاه‌های tailnet را مجبور به استفاده از آن نمی‌کند. هر کلاینت باید Exit Node را انتخاب کند و سیاست دسترسی tailnet نیز باید اجازه استفاده از آن را بدهد.

## ۶. سیاست شبکه

مالک یا مدیر tailnet کنترل می‌کند که کدام دستگاه‌ها و کاربران اجازه استفاده از Exit Node را داشته باشند. قابل مشاهده بودن یک دستگاه در tailnet لزوماً به معنای مجاز بودن همه کاربران برای عبور ترافیک اینترنت از آن نیست.

## ۷. اصول طراحی

- استفاده از قابلیت‌های موجود و پشتیبانی‌شده Tailscale.
- تفکیک روشن مسئولیت دروازه و کلاینت.
- خودداری از در معرض اینترنت قرار دادن سرویس‌های غیرضروری.
- استفاده از سیاست‌های دسترسی با حداقل سطح مجوز.
- بررسی مسیر واقعی به‌جای فرض فعال بودن آن.
- جدا نگه داشتن دستورالعمل‌های مخصوص هر پلتفرم.

---
