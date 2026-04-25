<div dir="rtl">

# معرفی حالت‌های اصلی پروکسی

نوا پروکسی از ۶ حالت پروکسی پشتیبانی می‌کند تا بتواند محیط‌های شبکه‌ای مختلف و نیازهای دورزدن محدودیت‌ها را پوشش دهد.

<br>

<div dir="rtl" style="text-align: right;">
<h3><strong><span dir="ltr">1. Transparent (Direct)</span></strong></h3>
</div>

- **معماری:**  
  کلاینت -> گره بهینه‌سازی -> سایت مقصد

- **اصل کار:**  
  رزولوشن <abbr title="DNS">دی‌ان‌اس</abbr> محلی را تغییر می‌دهد یا مستقیماً به <abbr title="IP">آی‌پی</abbr> مقصد متصل می‌شود بدون آنکه نشست <abbr title="TLS">تی‌ال‌اس</abbr> را خاتمه دهد. مناسب برای محیط‌هایی که فقط مشکل «مسمومیت <abbr title="DNS">دی‌ان‌اس</abbr>» وجود دارد.

<br>

<div dir="rtl" style="text-align: right;">
<h3><strong><span dir="ltr">2. MITM (Intermediate)</span></strong></h3>
</div>

- **معماری:**  
  کلاینت -> نوا پروکسی (رمزگشایی با گواهی <abbr title="Certificate Authority">سی‌ای</abbr>) -> سایت مقصد

- **اصل کار:**  
  درخواست را با استفاده از گواهی ریشه محلی رمزگشایی کرده، سپس <abbr title="Custom Host/SNI">هاست/اس‌ان‌آی</abbr> سفارشی را تغییر می‌دهد یا از «تزریق <abbr title="Encrypted Client Hello">ئی‌سی‌اچ</abbr>» استفاده می‌کند و در نهایت آن را ارسال می‌کند.

- **پیش‌نیاز:**  
  باید گواهی ریشه محلی نصب شده باشد.

- **توجه:**  
  اگر تأیید گواهی با شکست مواجه شد، در تنظیمات روی «نصب مجدد گواهی» کلیک کنید.

<br>

<div dir="rtl" style="text-align: right;">
<h3><strong><span dir="ltr">3. QUIC (HTTP/3 Replay)</span></strong></h3>
</div>

- **معماری:**  
  کلاینت -> بازپخش <abbr title="HTTP/3">اچ۳</abbr> محلی -> سایت مقصد

- **اصل کار:**  
  اتصال کلاینت به پروکسی به صورت <abbr title="HTTPS">اچ‌تی‌تی‌پی‌اس</abbr> استاندارد است، اما اتصال پروکسی به مقصد به <abbr title="HTTP/3">اچ‌تی‌تی‌پی نسخه ۳</abbr> اجباری می‌شود. از قابلیت «آشفت‌سازی» کتابخانه <abbr title="quic-go">کوئیک-گو</abbr> برای دورزدن تشخیص <abbr title="Server Name Indication">اس‌ان‌آی</abbr> استفاده می‌کند.

- **زمان استفاده:**  
  وقتی سایت مقصد از <abbr title="HTTP/3">اچ۳</abbr> پشتیبانی می‌کند (مثل گوگل، یوتیوب) و «تکه‌تکه‌سازی <abbr title="TLS">تی‌ال‌اس</abbr>» نیز مؤثر نیست.

<br>

<div dir="rtl" style="text-align: right;">
<h3><strong><span dir="ltr">4. TLS-RF (TLS Fragmentation)</span></strong></h3>
</div>

- **معماری:**  
  کلاینت -> هاندشیک تکه‌تکه‌شده -> سایت مقصد

- **اصل کار:**  
  یک طرح سفارشی برای مبهم‌سازی ویژگی‌های هاندشیک <abbr title="TLS">تی‌ال‌اس</abbr>. کارهای زیر را انجام می‌دهد:
    - **تکه‌تکه‌سازی چندلایه:** بسته‌های «هاندشیک» را در چندین لایه رکورد <abbr title="TLS">تی‌ال‌اس</abbr> یا چند قطعه <abbr title="TCP">تی‌سی‌پی</abbr> قرار می‌دهد.
    - **برش نقطه‌ای دقیق:** تمایل به برش در آخرین نقطه (دات) نام دامنه <abbr title="SNI">اس‌ان‌آی</abbr> دارد.
    - **تداخل تأخیر زمانی:** تأخیر کم (مثلاً ۵۰ میلی‌ثانیه) بین قطعات ایجاد می‌کند تا بازسازی بلادرنگ توسط «فایروال» مختل شود.
    - **مبهم‌سازی ویژگی:** شماره نسخه فرعی <abbr title="TLS">تی‌ال‌اس</abbr> را تغییر می‌دهد یا از «تزریق داده <abbr title="Out-Of-Band">او‌او‌بی</abbr>» استفاده می‌کند.

- **نکته:**  
  نرخ موفقیت به روش «بازرسی عمیق بسته» (<abbr title="Deep Packet Inspection">دی‌پی‌آی</abbr>) بستگی دارد و ممکن است با گذشت زمان کاهش یابد.

<br>

<div dir="rtl" style="text-align: right;">
<h3><strong><span dir="ltr">5. Server (Reverse Proxy Relay)</span></strong></h3>
</div>

- **معماری:**  
  کلاینت -> گره بهینه‌سازی (<abbr title="Cloudflare Workers">ورکر کلودفلر</abbr> / <abbr title="Virtual Private Server">سرور مجازی خصوصی</abbr>) -> سایت مقصد

- **اصل کار:**  
  - **اتصال بدون ویژگی:** از تغییر سفارشی در لایه ۷ (با قالب `{token}/{target_host}/{path}`) به جای پروتکل‌های استاندارد پروکسی استفاده می‌کند.
  - **پنهان‌سازی ترافیک:** به صورت ترافیک عادی <abbr title="HTTPS">اچ‌تی‌تی‌پی‌اس</abbr> دیده می‌شود. برای توکن‌های نامعتبر خطای «۴۰۴ پیدا نشد» برمی‌گرداند.
  - **پالایش امنیتی:** سرآیندهای شناسایی مانند <abbr title="X-Forwarded-For">ایکس-فوروارد-فور</abbr> را حذف و سیاست‌های محدودکننده <abbr title="Content Security Policy">سی‌اس‌پی</abbr> را حذف می‌کند.

- **مورد استفاده:**  
  دورزدن مسدودیت مبتنی بر <abbr title="IP">آی‌پی</abbr> یا اتصالات مستقیم با تأخیر بالا.

<br>

<div dir="rtl" style="text-align: right;">
<h3><strong><span dir="ltr">6. WARP (Masque Tunnel Acceleration)</span></strong></h3>
</div>

- **معماری:**  
  کلاینت -> تونل محلی <abbr title="WARP">وارپ</abbr> -> سایت مقصد

- **اصل کار:**  
  از فایل اجرایی داخلی <abbr title="usque.exe">یوسکیو.ایی‌کس‌ئی</abbr> برای ایجاد تونل <abbr title="Cloudflare WARP Masque">کلودفلیر وارپ ماسک</abbr> استفاده می‌کند.

- **مورد استفاده:**  
  گرفتن یک <abbr title="Clean IP">آی‌پی تمیز</abbr> برای دورزدن محدودیت‌های خاص سایت‌ها (مثلاً برای سرویس <abbr title="ChatGPT">چت‌جی‌پی‌تی</abbr>).

</div>