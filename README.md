> Deployment warning: Railway prohibits proxy/VPN workloads. Do not deploy this project there. Startup is blocked when Railway runtime variables are detected. This does not stop an existing deployment or guarantee account safety: stop/remove existing Railway services in the dashboard. Move to a provider that explicitly permits this workload. Do not remove Railway variables to bypass this guard. Policy: https://railway.com/legal/acceptable-use

# iPanel v7 — پنل همه‌کاره Railway (رابط iOS)

## قابلیت‌های کلیدی نسخه ۷
1. **تنظیم تونل اختصاصی هنگام ساخت و ویرایش کاربر**:
   - هنگام ساخت یا ویرایش هر کاربر، سوییچ **«استفاده از تونل (کلادفلر)»** قرار دارد.
   - اگر خاموش باشد، کانفیگ‌های آن کاربر به‌صورت **مستقیم (Direct Railway)** بدون تونل ساخته می‌شوند.
   - اگر روشن باشد، می‌توانید انتخاب کنید از **تونل اصلی پنل**، **ورکر کلادفلر (CF Worker)** یا **تونل Cloudflared** استفاده کند.
2. **انتخاب حالت تونل در تنظیمات**: Direct / CF Worker (ساخت خودکار با API Token) / Cloudflared Zero Trust Tunnel.
3. **انتخاب چندپورته + گزینه «✓ همه پورت‌ها»**: پشتیبانی از تمام ۱۳ پورت استاندارد کلادفلر.
4. **انتخاب همزمان همه پروتکل‌ها و ترنسپورت‌ها**: VLESS + Trojan روی WebSocket (`/ws`)، HTTPUpgrade (`/hu`) و XHTTP (`/xhttp`).
5. **تغییر ریجن خروجی**: تغییر ریجن کلادفلر + پروکسی‌های SOCKS5 و HTTP.
