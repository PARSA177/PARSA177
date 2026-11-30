# سلام، من پارسا توانا هستم 👋

**توسعه‌دهندهٔ پایتون | توسعهٔ بک‌اند با جنگو | طراحی سیستم و گردش‌کارهای هوش مصنوعی**

با پایتون برنامه می‌سازم، روی بک‌اندهای جنگو کار می‌کنم و گردش‌کارهای هوش مصنوعی طراحی می‌کنم. در طراحی این گردش‌کارها مشخص می‌کنم هر عامل چه کاری انجام بدهد، چه داده‌ای بگیرد و خروجی‌اش چطور بررسی شود.

## پروژهٔ شاخص

### AA-ITS — سامانهٔ یادگیری تطبیقی ریاضی | طراحی معماری و نمونه‌های محلی

دارم AA-ITS را برای یادگیری تطبیقی ریاضی دبیرستان طراحی می‌کنم. این پروژه هنوز در مراحل اولیه است. در معماری آن، بخش **System** مسئول محتوا، تولید سؤال و کنترل دسترسی است و بخش **Library** شواهد یادگیری را تحلیل می‌کند و از روی آن‌ها گزارش پیشرفت می‌سازد.

- **تولید سؤال و ردیابی شواهد:** در این طراحی، منابع نسخه‌بندی می‌شوند، سؤال‌ها جداگانه بازبینی می‌شوند و ساختار داده‌های ردوبدل‌شده با **JSON Schema** تعریف می‌شود. اگر منبع یک سؤال یا کلید پاسخ عوض شود، می‌توان مشخص کرد کدام گزارش‌ها ممکن است به بازبینی نیاز داشته باشند.
- **نمونهٔ امتیازدهی:** در طراحی Library با **Python**، از **Glicko‑2** برای به‌روزرسانی امتیازها در دوره‌های مشخص استفاده شده است. محاسبهٔ عددی از قواعد آموزشی جداست؛ مثلاً اینکه کدام پاسخ شاهد مستقلی از یادگیری به حساب می‌آید، بیرون از موتور امتیازدهی تعیین می‌شود. محاسبهٔ جداگانه‌ای با `Decimal` نتیجهٔ نمونهٔ محلی را بازتولید کرد، اما اختلاف امتیاز و پارامتر نوسان با نمونهٔ منتشرشده هنوز از حدود خطای تعیین‌شده بیشتر است.
- **معماری داشبورد:** در پشتهٔ پیشنهادی، **Python** برای Library، **PostgreSQL** برای ذخیره‌سازی نسخه‌های داده و **Node.js** برای نمایش گزارش‌هایی در نظر گرفته شده‌اند که کاربر مجاز به دیدنشان است. طبق این طراحی، باز کردن دوبارهٔ داشبورد نه امتیازها را از نو محاسبه می‌کند و نه شواهد یادگیری تازه‌ای می‌سازد. داشبورد بین «مقدار ثبت‌شده صفر است» و «داده‌ای ثبت نشده» فرق می‌گذارد.
- **اعتبارسنجی محلی:** در بستهٔ تحویل، بررسی ۹ نمونهٔ ساختگی کارنامه با Python و Node.js و ۶ نمونهٔ ردیابی منبع با SQLite در حافظه ثبت شده است. ابزار بررسی بسته، یکپارچگی فایل‌ها را چک می‌کند و همین نمونه‌های ثابت را دوباره اجرا می‌کند؛ این بررسی معادل آزمون یک سامانهٔ مستقر نیست.

**وضعیت پروژه:** یادداشت پشتهٔ فنی Library (r6) و بستهٔ بازبینی مدرسه (r8) معماری و نمونه‌های محلی را مستند می‌کنند. یکپارچه‌سازی زندهٔ PostgreSQL و داشبورد در این بسته آزمایش نشده است. بازبینی انسانی هنوز انجام نشده و آزمون‌های پذیرش محصول هم اجرا نشده‌اند.

## مهارت‌ها

### هوش مصنوعی، یادگیری ماشین و عامل‌ها

![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?style=flat-square&logo=pytorch&logoColor=white)
![TensorFlow](https://img.shields.io/badge/TensorFlow-EF6C00?style=flat-square&logo=tensorflow&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white)
![Machine Learning](https://img.shields.io/badge/Machine_Learning-6D28D9?style=flat-square)
![Multi-Agent Workflow Design](https://img.shields.io/badge/Multi--Agent_Workflow_Design-0E7490?style=flat-square)
![Lightweight Language Models](https://img.shields.io/badge/Lightweight_Language_Models-4F46E5?style=flat-square)

### OCR و بینایی ماشین

![OpenCV](https://img.shields.io/badge/OpenCV-3655A0?style=flat-square&logo=opencv&logoColor=white)
![OCR](https://img.shields.io/badge/OCR-0F766E?style=flat-square)
![Computer Vision](https://img.shields.io/badge/Computer_Vision-404EAB?style=flat-square)
![Face Detection](https://img.shields.io/badge/Face_Detection-7E22CE?style=flat-square)

### زبان‌های برنامه‌نویسی

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![C++](https://img.shields.io/badge/C%2B%2B-00599C?style=flat-square&logo=cplusplus&logoColor=white)

### بک‌اند و پایگاه داده

![Django](https://img.shields.io/badge/Django-092E20?style=flat-square&logo=django&logoColor=white)
![Node.js](https://img.shields.io/badge/Node.js-35682D?style=flat-square&logo=nodedotjs&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-475569?style=flat-square)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?style=flat-square&logo=postgresql&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)

### وب، دسکتاپ و داشبورد

![HTML](https://img.shields.io/badge/HTML-C2410C?style=flat-square&logo=html5&logoColor=white)
![CSS](https://img.shields.io/badge/CSS-663399?style=flat-square&logo=css&logoColor=white)
![Tk](https://img.shields.io/badge/Tk-1D4ED8?style=flat-square)
![PyQt](https://img.shields.io/badge/PyQt-166534?style=flat-square&logo=qt&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-B91C1C?style=flat-square&logo=streamlit&logoColor=white)

### طراحی سیستم و اتوماسیون

![Software Architecture](https://img.shields.io/badge/Software_Architecture-334155?style=flat-square)
![Workflow Automation](https://img.shields.io/badge/Workflow_Automation-0F766E?style=flat-square)
![JSON Schema](https://img.shields.io/badge/JSON_Schema-3730A3?style=flat-square)
![Data Contract Testing](https://img.shields.io/badge/Data_Contract_Testing-5B21B6?style=flat-square)
![Mermaid](https://img.shields.io/badge/Mermaid-BE185D?style=flat-square&logo=mermaid&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-166534?style=flat-square)

## راه‌های ارتباطی

[![Gmail](https://img.shields.io/badge/Gmail-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:gitparsa773@gmail.com)
[![Telegram @gamep3t3](https://img.shields.io/badge/Telegram-%40gamep3t3-007EAD?style=flat-square&logo=telegram&logoColor=white)](https://t.me/gamep3t3)
[![Telegram @gamep3t](https://img.shields.io/badge/Telegram-%40gamep3t-007EAD?style=flat-square&logo=telegram&logoColor=white)](https://t.me/gamep3t)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-0A66C2?style=flat-square)](https://www.linkedin.com/in/parsa-tavana-531597395)
