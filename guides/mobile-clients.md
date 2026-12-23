[فارسی — رفتن به نسخه فارسی](#mobile-persian)

# Mobile Client Guide

## 1. Purpose

This guide explains how to use a configured MeshGate exit node from Android and iOS.

Mobile devices are treated as clients in this guide. Exit-node hosting support is platform-specific and should be checked separately.

## 2. Requirements

- Tailscale installed on the phone.
- The phone authenticated into the same tailnet as the gateway.
- An approved exit node available to the user.
- A working mobile or Wi-Fi internet connection.

## 3. Android

1. Install Tailscale from the official [Tailscale download page](https://tailscale.com/download).
2. Sign in to the correct tailnet.
3. Open the Tailscale app.
4. Locate the **Exit Node** section.
5. Select the intended gateway.
6. Enable **Allow LAN access** only if you need to access the phone's local network while using the exit node.
7. Confirm that the selected exit node is shown as active.

To disconnect, return to the Exit Node section and select **None**.

## 4. iOS

1. Install Tailscale from the official download page or the relevant app store listing.
2. Sign in to the correct tailnet.
3. Open the Tailscale app.
4. Locate the exit-node selection control.
5. Select the intended gateway.
6. Confirm that the selected exit node is active.

To stop using it, select **None**.

The interface and available local-network controls may differ by app version and operating-system release.

## 5. Verification

- Confirm that the app shows the selected exit node.
- Check the phone's public IP address.
- Confirm that it corresponds to the gateway's internet connection.
- Test the apps you intend to use.
- Switch between Wi-Fi and mobile data and test again if both connection types matter.

## 6. Mobile-specific considerations

- Mobile operating systems may pause background activity or change network interfaces.
- Battery-saving features may affect background connectivity.
- Switching between Wi-Fi and cellular data may temporarily interrupt the connection.
- A mobile client using an exit node does not automatically make the phone an exit-node host.
- Local-network access is a separate choice from internet routing through the exit node.

---

<a id="mobile-persian"></a>
## نسخه فارسی — راهنمای کلاینت‌های موبایل

[English — بازگشت به نسخه انگلیسی](#mobile-client-guide)

## ۱. هدف

این راهنما نحوه استفاده از Exit Node پیکربندی‌شده MeshGate را در Android و iOS توضیح می‌دهد.

در این راهنما دستگاه‌های موبایل به‌عنوان کلاینت در نظر گرفته شده‌اند. پشتیبانی از میزبانی Exit Node به پلتفرم بستگی دارد و باید جداگانه بررسی شود.

## ۲. پیش‌نیازها

- نصب Tailscale روی گوشی.
- ورود گوشی به همان tailnet دستگاه دروازه.
- وجود Exit Node تأییدشده و قابل استفاده برای کاربر.
- اتصال اینترنت فعال از طریق Wi-Fi یا شبکه موبایل.

## ۳. Android

۱. Tailscale را از [صفحه رسمی دریافت Tailscale](https://tailscale.com/download) نصب کنید.  
۲. وارد tailnet صحیح شوید.  
۳. اپلیکیشن Tailscale را باز کنید.  
۴. بخش **Exit Node** را پیدا کنید.  
۵. دروازه موردنظر را انتخاب کنید.  
۶. فقط در صورت نیاز به دسترسی به شبکه محلی گوشی هنگام استفاده از Exit Node، گزینه **Allow LAN access** را فعال کنید.  
۷. مطمئن شوید Exit Node انتخاب‌شده به‌عنوان فعال نمایش داده می‌شود.

برای قطع اتصال، به بخش Exit Node برگردید و گزینه **None** را انتخاب کنید.

## ۴. iOS

۱. Tailscale را از صفحه رسمی دریافت یا فروشگاه اپلیکیشن مربوطه نصب کنید.  
۲. وارد tailnet صحیح شوید.  
۳. اپلیکیشن Tailscale را باز کنید.  
۴. کنترل انتخاب Exit Node را پیدا کنید.  
۵. دروازه موردنظر را انتخاب کنید.  
۶. فعال بودن Exit Node انتخاب‌شده را بررسی کنید.

برای توقف استفاده، گزینه **None** را انتخاب کنید.

رابط کاربری و کنترل‌های دسترسی به شبکه محلی ممکن است بر اساس نسخه برنامه و سیستم‌عامل متفاوت باشند.

## ۵. بررسی عملکرد

- مطمئن شوید برنامه Exit Node انتخاب‌شده را نشان می‌دهد.
- IP عمومی گوشی را بررسی کنید.
- مطمئن شوید این آدرس با اتصال اینترنت دروازه مطابقت دارد.
- برنامه‌هایی را که قصد استفاده از آن‌ها را دارید آزمایش کنید.
- اگر هر دو نوع اتصال مهم هستند، بین Wi-Fi و اینترنت موبایل جابه‌جا شوید و دوباره آزمایش کنید.

## ۶. ملاحظات مخصوص موبایل

- سیستم‌عامل‌های موبایل ممکن است فعالیت پس‌زمینه را محدود کنند یا رابط شبکه را تغییر دهند.
- قابلیت‌های صرفه‌جویی باتری می‌توانند روی اتصال پس‌زمینه تأثیر بگذارند.
- جابه‌جایی بین Wi-Fi و اینترنت موبایل ممکن است اتصال را موقتاً قطع کند.
- استفاده گوشی به‌عنوان کلاینت Exit Node به‌صورت خودکار آن را به میزبان Exit Node تبدیل نمی‌کند.
- دسترسی به شبکه محلی، تنظیمی جدا از مسیریابی اینترنت از طریق Exit Node است.

---
