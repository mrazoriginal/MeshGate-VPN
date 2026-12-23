[فارسی — رفتن به نسخه فارسی](#windows-guide-persian)

# Windows Exit Node Guide

## 1. Purpose

This guide explains how to use a compatible Windows computer as a MeshGate gateway.

The computer must remain powered on and connected to the internet while other devices use it as an exit node.

## 2. Requirements

- A supported Windows installation.
- Tailscale installed on the Windows computer.
- The computer authenticated into the correct tailnet.
- Administrative permission to approve the exit node, if required.
- A stable internet connection.

Download Tailscale from the [official download page](https://tailscale.com/download).

## 3. Configure Windows as an exit node

1. Install and open Tailscale.
2. Sign in to the intended tailnet.
3. Open the Tailscale client interface.
4. Locate the **Exit node** option.
5. Select **Run exit node**.
6. Open the [Tailscale Machines admin page](https://login.tailscale.com/admin/machines).
7. Locate the Windows computer.
8. If approval is pending, approve its exit-node routing permission.

The exact wording and location of controls can vary by client version.

## 4. Configure client access

On the client device:

1. Open Tailscale.
2. Confirm that the device is signed in to the same tailnet.
3. Open the exit-node selection menu.
4. Select the Windows gateway.
5. Enable local-network access only if you need to reach devices on the client's local network.

## 5. Verify

- Confirm that the client indicates the Windows exit node is active.
- Check the client's public IP address.
- Confirm that it matches the Windows gateway's public internet address.
- Test the applications you need.
- Test local-network access separately if enabled.

## 6. Operational considerations

- Prevent the Windows computer from sleeping while it is expected to provide gateway service.
- Keep Tailscale updated.
- Keep Windows and security updates current.
- Do not disable the Windows firewall as a troubleshooting shortcut.
- Avoid exposing remote-management services to the public internet.
- A reboot, network change, or loss of internet connectivity may interrupt gateway availability.

## 7. Troubleshooting

| Problem | Check |
|---|---|
| Exit-node option missing | Update Tailscale, check platform support and tailnet permissions |
| Gateway not visible | Confirm both devices are in the same tailnet |
| Approval pending | Review the Machines admin page |
| Client connects but public IP does not change | Confirm the client actually selected the exit node |
| Internet stops working | Disable the exit node and test the gateway's normal connection |
| Gateway disappears | Check sleep settings, internet connectivity and Tailscale status |

For additional diagnostics, see `docs/troubleshooting.md`.

---

<a id="windows-guide-persian"></a>
## نسخه فارسی — راه‌اندازی Exit Node در Windows

[English — بازگشت به نسخه انگلیسی](#windows-exit-node-guide)

## ۱. هدف

این راهنما نحوه استفاده از یک رایانه سازگار با Windows به‌عنوان دروازه MeshGate را توضیح می‌دهد.

تا زمانی که دستگاه‌های دیگر از آن به‌عنوان Exit Node استفاده می‌کنند، رایانه باید روشن و متصل به اینترنت باقی بماند.

## ۲. پیش‌نیازها

- نسخه پشتیبانی‌شده Windows.
- نصب Tailscale روی رایانه Windows.
- ورود رایانه به tailnet صحیح.
- مجوز مدیریتی برای تأیید Exit Node، در صورت نیاز.
- اتصال اینترنت پایدار.

Tailscale را از [صفحه رسمی دریافت](https://tailscale.com/download) کنید.

## ۳. پیکربندی Windows به‌عنوان Exit Node

۱. Tailscale را نصب و اجرا کنید.  
۲. وارد tailnet موردنظر شوید.  
۳. رابط کاربری Tailscale را باز کنید.  
۴. گزینه **Exit node** را پیدا کنید.  
۵. گزینه **Run exit node** را انتخاب کنید.  
۶. صفحه [مدیریت دستگاه‌های Tailscale](https://login.tailscale.com/admin/machines) را باز کنید.  
۷. رایانه Windows را پیدا کنید.  
۸. اگر تأیید دسترسی در انتظار است، مجوز مسیریابی Exit Node را تأیید کنید.

عبارت دقیق گزینه‌ها و محل آن‌ها ممکن است با نسخه کلاینت متفاوت باشد.

## ۴. تنظیم دسترسی کلاینت

در دستگاه کلاینت:

۱. Tailscale را باز کنید.  
۲. مطمئن شوید دستگاه به همان tailnet وارد شده است.  
۳. منوی انتخاب Exit Node را باز کنید.  
۴. دروازه Windows را انتخاب کنید.  
۵. فقط در صورتی دسترسی به شبکه محلی را فعال کنید که لازم است به دستگاه‌های شبکه محلی کلاینت دسترسی داشته باشید.

## ۵. بررسی عملکرد

- مطمئن شوید کلاینت، Exit Node ویندوز را فعال نشان می‌دهد.
- آدرس IP عمومی کلاینت را بررسی کنید.
- مطمئن شوید این آدرس با آدرس عمومی اینترنت دروازه Windows مطابقت دارد.
- برنامه‌های موردنیاز را آزمایش کنید.
- در صورت فعال بودن، دسترسی به شبکه محلی را جداگانه آزمایش کنید.

## ۶. ملاحظات عملیاتی

- اگر قرار است رایانه نقش دروازه را حفظ کند، از ورود آن به حالت Sleep جلوگیری کنید.
- Tailscale را به‌روز نگه دارید.
- به‌روزرسانی‌های Windows و امنیتی را نصب کنید.
- برای عیب‌یابی، فایروال Windows را به‌طور کامل غیرفعال نکنید.
- از در معرض اینترنت قرار دادن سرویس‌های مدیریت از راه دور خودداری کنید.
- راه‌اندازی مجدد، تغییر شبکه یا قطع اینترنت می‌تواند دسترسی به دروازه را مختل کند.

## ۷. عیب‌یابی

| مشکل | موارد قابل بررسی |
|---|---|
| گزینه Exit Node وجود ندارد | به‌روزرسانی Tailscale، پشتیبانی پلتفرم و مجوزهای tailnet |
| دروازه دیده نمی‌شود | ورود هر دو دستگاه به یک tailnet |
| تأیید در انتظار است | صفحه مدیریت Machines |
| کلاینت متصل است اما IP عمومی تغییر نمی‌کند | انتخاب واقعی Exit Node در کلاینت |
| اینترنت قطع می‌شود | غیرفعال کردن Exit Node و آزمایش اتصال عادی دروازه |
| دروازه ناپدید می‌شود | تنظیمات Sleep، اتصال اینترنت و وضعیت Tailscale |

برای بررسی‌های بیشتر، فایل `docs/troubleshooting.md` را مطالعه کنید.

---
