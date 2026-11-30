# سلام، من پارسا توانا هستم 👋

**توسعه‌دهندهٔ پایتون | طراحی سایت و بک‌اند جنگو | معماری نرم‌افزار**

با پایتون برنامه می‌سازم، سایت طراحی می‌کنم و برای بک‌اند از جنگو استفاده می‌کنم. روی یک سامانهٔ مدرسه هم کار کرده‌ام؛ هم روی رابط صفحات و رفع باگ‌های ظاهری، هم روی قابلیت‌های سمت سرور. به طراحی گردش‌کارهای هوش مصنوعی علاقه دارم، به‌خصوص اینکه هر عامل چه داده‌ای بگیرد، چه کاری انجام بدهد و خروجی‌اش چطور بررسی شود.

## پروژه‌های من

### AA-ITS | سامانهٔ یادگیری تطبیقی ریاضی

دارم AA-ITS را برای یادگیری ریاضی دبیرستان طراحی می‌کنم. ایده این است که سیستم برای شخصی‌سازی مسیر یادگیری، هم شواهدی مثل پاسخ‌ها و پیشرفت دانش‌آموز را در نظر بگیرد و هم از پروندهٔ روان‌شناختی و عاطفی او در چارچوب طراحی سامانه استفاده کند.

در معماری پروژه، بخش **System** مسئول محتوا، تولید سؤال و کنترل دسترسی است. بخش **Library** پاسخ‌ها و شواهد یادگیری را تحلیل می‌کند و گزارش پیشرفت می‌سازد. این جداسازی کمک می‌کند مثلاً وقتی منبع یک سؤال یا کلید پاسخ عوض می‌شود، مشخص باشد کدام گزارش‌ها ممکن است به بازبینی نیاز داشته باشند. قالب داده‌ای که بین این دو بخش ردوبدل می‌شود با **JSON Schema** تعریف شده است.

برای تخمین سطح دانش‌آموز از **Glicko‑2** به‌عنوان پایهٔ نمونهٔ پایتونی استفاده کرده‌ام. محاسبهٔ امتیاز از قواعد آموزشی جداست؛ مثلاً اینکه کدام پاسخ واقعاً شاهد مستقلی از یادگیری است، خارج از موتور امتیازدهی تعیین می‌شود. یک محاسبهٔ دوم با `Decimal` نتیجهٔ نمونهٔ محلی را بازتولید کرد، اما امتیاز و پارامتر نوسان هنوز در محدودهٔ خطای تعیین‌شده با نمونهٔ منتشرشده هم‌خوان نیستند.

برای داشبورد، **PostgreSQL** گزینهٔ پیشنهادی برای نگهداری نسخه‌های داده است و **Node.js** برای نمایش گزارش‌ها در نظر گرفته شده. در این طراحی، باز کردن دوبارهٔ داشبورد امتیاز تازه‌ای نمی‌سازد؛ گزارش هم بین «صفر ثبت‌شده» و «هنوز داده‌ای نداریم» فرق می‌گذارد.

**وضعیت فعلی:** پروژه در مرحلهٔ طراحی معماری و نمونه‌سازی محلی است. در مستندات r6 و r8، بررسی محلی ۹ نمونهٔ ساختگیِ کارنامه با Python و Node.js و ۶ نمونهٔ ردیابی منبع با SQLite ثبت شده است. یکپارچه‌سازی زندهٔ PostgreSQL و داشبورد هنوز آزمایش نشده، بازبینی انسانی در انتظار انجام است و آزمون‌های پذیرش محصول اجرا نشده‌اند.

### [WiFiPocket](https://github.com/PARSA177/WiFiPocket) | ابزار مدیریت پروفایل‌های وای‌فای

یک برنامهٔ دسکتاپ با **Python و PyQt5** برای مدیریت، پشتیبان‌گیری و بازیابی پروفایل‌های وای‌فای. روی رابط راست‌چین و تم تیرهٔ برنامه کار کرده‌ام و برای ویندوز فایل نصب ساخته‌ام.

## مهارت‌ها و ابزارها

### طراحی وب و بک‌اند

![Web Design](https://img.shields.io/badge/Web_Design-2563EB?style=flat-square)
![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![HTML](https://img.shields.io/badge/HTML-C2410C?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)

### دسکتاپ، داشبورد و پردازش تصویر

![PyQt](https://img.shields.io/badge/PyQt-166534?style=flat-square&logo=qt&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-B91C1C?style=flat-square&logo=streamlit&logoColor=white)
![OpenCV](https://img.shields.io/badge/OpenCV-3655A0?style=flat-square&logo=opencv&logoColor=white)

### معماری، اعتبارسنجی و اتوماسیون

![Software Architecture](https://img.shields.io/badge/Software_Architecture-334155?style=flat-square)
![Multi-Agent Workflow Design](https://img.shields.io/badge/Multi--Agent_Workflow_Design-0E7490?style=flat-square)
![Workflow Automation](https://img.shields.io/badge/Workflow_Automation-0F766E?style=flat-square)
![JSON Schema](https://img.shields.io/badge/JSON_Schema-3730A3?style=flat-square)
![Data Contract Testing](https://img.shields.io/badge/Data_Contract_Testing-5B21B6?style=flat-square)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Node.js](https://img.shields.io/badge/Node.js-35682D?style=flat-square&logo=nodedotjs&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)
![Mermaid](https://img.shields.io/badge/Mermaid-BE185D?style=flat-square&logo=mermaid&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-166534?style=flat-square)

در AA-ITS، از JavaScript، Node.js و Playwright برای رندر خودکار نمودارها و از SQLite برای بررسی نمونه‌های محلی استفاده شده است.

## علاقه‌مندی‌ها و ابزارهایی که دنبال می‌کنم

![OCR](https://img.shields.io/badge/OCR-0F766E?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-404EAB?style=flat-square)
![Face Detection](https://img.shields.io/badge/Face_Detection-7E22CE?style=flat-square)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-6D28D9?style=flat-square)
![Lightweight Language Models](https://img.shields.io/badge/Lightweight_Language_Models-4F46E5?style=flat-square)
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-EF6C00?style=flat-square&logo=tensorflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)
![Tkinter](https://img.shields.io/badge/Tkinter-1D4ED8?style=flat-square)

## راه‌های ارتباطی

[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gitparsa773@gmail.com)
[![Telegram @gamep3t3](https://img.shields.io/badge/Telegram-%40gamep3t3-007EAD?style=flat-square&logo=telegram&logoColor=white)](https://t.me/gamep3t3)
[![Telegram @gamep3t](https://img.shields.io/badge/Telegram-%40gamep3t-007EAD?style=flat-square&logo=telegram&logoColor=white)](https://t.me/gamep3t)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/parsa-tavana-531597395)
