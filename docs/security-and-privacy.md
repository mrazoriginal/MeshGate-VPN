[فارسی — رفتن به نسخه فارسی](#security-persian)

# Security and Privacy

## 1. Scope

MeshGate relies on Tailscale and the security properties of the underlying technologies. It does not independently audit, certify, or guarantee the security of Tailscale, WireGuard, operating systems, devices, or hosting providers.

## 2. Encryption

Tailscale uses WireGuard to encrypt traffic between devices. Direct and relayed connection types are designed to preserve end-to-end encryption.

Encryption in transit does not protect a compromised endpoint. A device with malware, a malicious administrator, or an insecure operating system can still expose data.

## 3. Gateway trust

The gateway is an important trust boundary.

The gateway's network connection is used to carry client traffic. The gateway operator may have visibility into metadata such as connection timing, volume, and destination IP addresses. HTTPS protects application content in transit between the client and the destination, but it does not hide all metadata.

Only use gateways you own or explicitly trust.

## 4. Account and access security

- Protect the Tailscale account with strong authentication.
- Review devices registered in the tailnet.
- Remove devices that are no longer trusted or needed.
- Restrict who can approve exit nodes.
- Review grants and access-control policies.
- Avoid granting broad access without a clear reason.
- Keep recovery methods secure.

## 5. Gateway hardening

- Keep the operating system and Tailscale updated.
- Use a firewall with a restrictive default policy.
- Expose only necessary services.
- Avoid password-based remote administration where stronger options are available.
- Use unique credentials and secure SSH configuration where applicable.
- Monitor unexpected logins and configuration changes.
- Secure physical access to gateway devices.

## 6. Privacy limitations

MeshGate does not guarantee anonymity.

A VPN exit node changes the apparent public source IP address for routed traffic. It does not eliminate account tracking, browser fingerprinting, cookies, device identifiers, DNS exposure outside the intended path, or tracking by websites and applications.

The gateway's internet provider may still observe that the gateway is communicating with Tailscale infrastructure and can observe traffic metadata available at its network boundary.

## 7. Third-party services

Tailscale, cloud providers, internet providers, operating-system vendors, and destination services have their own policies and technical controls. Review their terms and privacy documentation before use.

## 8. Security incident response

If a gateway or client may be compromised:

1. Stop using the affected device as an exit node.
2. Disconnect or remove the device from the tailnet if appropriate.
3. Review tailnet devices, access policies, and account sessions.
4. Change credentials if they may have been exposed.
5. Update or rebuild the affected system from a trusted source.
6. Re-enable access only after the device has been reviewed.

---

<a id="security-persian"></a>
## نسخه فارسی — امنیت و حریم خصوصی

[English — بازگشت به نسخه انگلیسی](#security-and-privacy)

## ۱. محدوده

MeshGate به Tailscale و ویژگی‌های امنیتی فناوری‌های زیربنایی آن متکی است. این پروژه به‌صورت مستقل امنیت Tailscale، WireGuard، سیستم‌عامل‌ها، دستگاه‌ها یا ارائه‌دهندگان میزبانی را ممیزی، تأیید یا تضمین نمی‌کند.

## ۲. رمزنگاری

Tailscale برای رمزنگاری ترافیک میان دستگاه‌ها از WireGuard استفاده می‌کند. اتصال‌های مستقیم و رله‌شده برای حفظ رمزنگاری سرتاسری طراحی شده‌اند.

رمزنگاری حین انتقال از یک دستگاه آلوده محافظت نمی‌کند. دستگاه دارای بدافزار، مدیر مخرب یا سیستم‌عامل ناامن همچنان می‌تواند اطلاعات را افشا کند.

## ۳. اعتماد به دروازه

دروازه یکی از مرزهای مهم اعتماد در این ساختار است.

اتصال اینترنت دروازه برای انتقال ترافیک کلاینت استفاده می‌شود. مدیر دروازه ممکن است به فراداده‌هایی مانند زمان اتصال، حجم ترافیک و آدرس IP مقصدها دسترسی داشته باشد. HTTPS از محتوای ارتباط برنامه در مسیر میان کلاینت و مقصد محافظت می‌کند، اما تمام فراداده‌ها را مخفی نمی‌کند.

فقط از دروازه‌هایی استفاده کنید که مالک آن‌ها هستید یا صراحتاً به آن‌ها اعتماد دارید.

## ۴. امنیت حساب و دسترسی

- از حساب Tailscale با احراز هویت قوی محافظت کنید.
- دستگاه‌های ثبت‌شده در tailnet را بررسی کنید.
- دستگاه‌هایی را که دیگر مورد اعتماد یا نیاز نیستند حذف کنید.
- افرادی را که اجازه تأیید Exit Node دارند محدود کنید.
- مجوزها و سیاست‌های کنترل دسترسی را بررسی کنید.
- بدون دلیل روشن، دسترسی گسترده اعطا نکنید.
- روش‌های بازیابی حساب را ایمن نگه دارید.

## ۵. ایمن‌سازی دروازه

- سیستم‌عامل و Tailscale را به‌روز نگه دارید.
- از فایروالی با سیاست پیش‌فرض محدودکننده استفاده کنید.
- فقط سرویس‌های ضروری را در دسترس قرار دهید.
- در صورت وجود روش‌های قوی‌تر، از مدیریت از راه دور مبتنی بر رمز عبور خودداری کنید.
- در صورت استفاده از SSH، اعتبارنامه‌های منحصربه‌فرد و پیکربندی امن داشته باشید.
- ورودهای غیرمنتظره و تغییرات پیکربندی را بررسی کنید.
- دسترسی فیزیکی به دستگاه‌های دروازه را ایمن کنید.

## ۶. محدودیت‌های حریم خصوصی

MeshGate ناشناس‌ماندن را تضمین نمی‌کند.

Exit Node آدرس IP عمومی مبدأ را برای ترافیک هدایت‌شده تغییر می‌دهد. اما ردیابی حساب‌ها، اثرانگشت مرورگر، کوکی‌ها، شناسه‌های دستگاه، افشای DNS خارج از مسیر موردنظر یا ردیابی توسط وب‌سایت‌ها و برنامه‌ها را از بین نمی‌برد.

ارائه‌دهنده اینترنت دروازه همچنان ممکن است متوجه ارتباط دروازه با زیرساخت Tailscale شود و فراداده‌های قابل مشاهده در مرز شبکه خود را مشاهده کند.

## ۷. سرویس‌های شخص ثالث

Tailscale، ارائه‌دهندگان ابری، شرکت‌های اینترنتی، فروشندگان سیستم‌عامل و سرویس‌های مقصد، سیاست‌ها و کنترل‌های فنی مخصوص خود را دارند. پیش از استفاده، شرایط و مستندات حریم خصوصی آن‌ها را بررسی کنید.

## ۸. واکنش به رخداد امنیتی

اگر احتمال می‌دهید یک دروازه یا کلاینت آلوده شده است:

۱. استفاده از دستگاه آسیب‌دیده به‌عنوان Exit Node را متوقف کنید.  
۲. در صورت لزوم، دستگاه را از tailnet جدا یا حذف کنید.  
۳. دستگاه‌های tailnet، سیاست‌های دسترسی و نشست‌های حساب را بررسی کنید.  
۴. اگر احتمال افشای اعتبارنامه وجود دارد، آن‌ها را تغییر دهید.  
۵. سیستم آسیب‌دیده را از یک منبع قابل اعتماد به‌روزرسانی یا دوباره نصب کنید.  
۶. تنها پس از بررسی دستگاه، دسترسی را دوباره فعال کنید.

---
