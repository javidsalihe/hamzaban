# طراحی دیتابیس پلتفرم دایرکتوری فارسی‌زبانان اروپا — نسخه ۲

**وضعیت:** پیشنهاد نهایی برای تأیید (مرحله ۵ از نقشه راه)
**موتور:** MySQL 8.x (InnoDB) | **چارچوب:** Django 6.1 + DRF
**بازار اول:** آلمان، برلین | **طراحی:** همه‌کشوری، چندزبانه، آماده درآمدزایی

این سند جایگزین `database-schema.md` نسخه ۱ است. ساختار آن بر پایه فایل شما ساخته شده و بعد از بازبینی دقیق در مواردی اصلاح شده است. جدول تغییرات در بخش ۱۸ آمده است.

---

## ۰. چطور این سند را بخوانیم

- نام جدول‌ها **snake_case جمع** است (نام فیزیکی در MySQL). در ERD و توضیحات، مفهوم هر جدول با همان نام آمده است.
- هر جدول سه چیز دارد: ستون‌ها، قیدها و ایندکس‌ها، و **قواعدی که دیتابیس نمی‌تواند اجرا کند** (برای لایه `services.py`).
- برچسب‌ها:
  - **[v1]** جدول در اولین migration ساخته می‌شود.
  - **[رزرو]** جدول طراحی شده ولی migration آن در فاز بعد است، تا بعداً بدون بازطراحی اضافه شود.
  - **(D#)** ستون ضدنرمال عمدی، ثبت‌شده در بخش ۱۳.
  - **(P#)** الگوی قید (بخش ۱).

---

## ۱. قراردادهای عمومی (برای همه جدول‌ها)

### ۱.۱ نوع‌ها

| مورد | قرارداد |
|---|---|
| کلید اصلی و خارجی | `BIGINT AUTO_INCREMENT` (مطابق `BigAutoField` جنگو) |
| شناسه عمومی API | `uuid CHAR(32) UNIQUE` روی `users`، `businesses`، `reviews`، `reports`. شناسه ترتیبی هرگز در URL و API عمومی نمی‌آید (جلوگیری از شمارش و حدس‌زدن) |
| زمان | `DATETIME(6)` و همیشه UTC (`USE_TZ=True`). نمایش با منطقه زمانی شعبه |
| پول | `DECIMAL(12,2)` همراه `currency_code CHAR(3)` |
| بولین | `BOOLEAN` |
| JSON | فقط برای لاگ و داده خام وب‌هوک. هیچ‌وقت برای داده‌ای که فیلتر می‌شود |
| کد زبان | BCP 47: `fa`، `fa-AF` (دری)، `de`، `en`، `ps`، `tg`، `tr` |

### ۱.۲ نام‌گذاری و تایم‌استمپ

- هر جدول `created_at` و `updated_at` دارد، مگر جدول‌های فقط‌افزودنی (`user_consents`، `audit_logs`) که فقط `created_at`/`recorded_at` دارند.
- `deleted_at` (حذف نرم) روی: `users`، `businesses`، `business_branches`، `business_media`، `offerings`، `reviews`. بقیه جدول‌ها حذف سخت می‌شوند و ثبت حذف در `audit_logs` است.

### ۱.۳ مجموعه‌های مقدار (Enum)

جنگو ستون ENUM واقعی MySQL نمی‌سازد. مقدارها `VARCHAR` با `choices` و قید `CHECK` هستند. قاعده انتخاب:

| اگر… | آنگاه… | مثال |
|---|---|---|
| ادمین یا کسب‌وکار روزی مقدار جدید لازم دارد | **جدول جداگانه** | نوع تماس، تگ، دسته، دلیل گزارش |
| کد برنامه روی هر مقدار رفتار خاص دارد | **VARCHAR + CHECK ثابت در کد** | وضعیت کسب‌وکار، نقش عضو |

### ۱.۴ الگوهای قید (P1 تا P4)

MySQL **ایندکس یکتای شرطی ندارد** (جنگو شرط `condition` را روی MySQL نادیده می‌گیرد) و در ایندکس یکتا هر `NULL` را «متفاوت» می‌شمارد. برای همین از ستون‌های محاسبه‌شده (`GeneratedField` در جنگو) استفاده می‌کنیم:

**P1 — حداکثر یک ردیف علامت‌دار** (مثلاً فقط یک شعبه اصلی برای هر کسب‌وکار)

```sql
main_flag TINYINT GENERATED ALWAYS AS (IF(is_main AND deleted_at IS NULL, 1, NULL)) STORED,
UNIQUE (business_id, main_flag)
-- چون NULL ها متفاوت‌اند، فقط یک ردیف با مقدار 1 می‌تواند وجود داشته باشد
```

**P2 — ستون nullable داخل ایندکس یکتا**

```sql
branch_key BIGINT GENERATED ALWAYS AS (IFNULL(branch_id, 0)) STORED,
UNIQUE (business_id, branch_key, contact_type_id, value)
```

**P3 — یکتایی فقط بین ردیف‌های حذف‌نشده**

```sql
live_key TINYINT GENERATED ALWAYS AS (IF(deleted_at IS NULL, 1, NULL)) STORED,
UNIQUE (user_id, business_id, live_key)
```

**P4 — دقیقاً یکی از چند کلید خارجی پر باشد** (به‌جای کلید چندریخت بدون یکپارچگی)

```sql
CHECK ((business_id IS NOT NULL) + (review_id IS NOT NULL) + (media_id IS NOT NULL) = 1)
```

### ۱.۵ نویسه‌ها و جستجو

1. **مجموعه نویسه:** `utf8mb4` و collation `utf8mb4_0900_ai_ci` (بدون حساسیت به بزرگی/کوچکی حروف و اعراب). ایجاد دیتابیس باید با همین collation باشد.
2. **slug** همیشه ASCII کوچک (`[a-z0-9-]`) و با **نویسه‌نگاری لاتین** حتی برای فارسی. دلیل: آدرس‌های یونیکد در اشتراک‌گذاری به `%D8%...` تبدیل و ناخوانا می‌شوند. نمونه: `/fa-af/berlin/neukoelln/afghan-restaurant/bagh-e-bala`.
3. **نرمال‌سازی متن فارسی هنگام نوشتن** (در `services.py`، روی `search_text`؛ متن نمایشی دست‌نخورده می‌ماند):
   - `ي` عربی به `ی`، `ك` عربی به `ک`
   - ارقام فارسی و عربی (`۱۲۳`، `١٢٣`) به `123`
   - حذف کشیده (ـ)
   - نیم‌فاصله (ZWNJ) به فاصله در `search_text`
   - NFKC
4. **FULLTEXT در MySQL:** پیش‌فرض‌ها برای فارسی مناسب نیستند. دو تنظیم در `docker-compose` (دستور اجرای MySQL) لازم است، و باید **قبل از ساخت ایندکس** اعمال شوند:
   - `innodb_ft_min_token_size=2` (پیش‌فرض ۳ است و کلمات دوحرفی فارسی ایندکس نمی‌شوند)
   - `innodb_ft_enable_stopword=OFF` (فهرست پیش‌فرض انگلیسی است)
5. **ایمیل** با حروف کوچک و trim ذخیره می‌شود.

### ۱.۶ ستون‌های مالکیت و دسترسی

هیچ جدولی رمز عبور یا کلید محرمانه خام نگه نمی‌دارد. توکن‌ها فقط **هش** هستند. فایل‌های حساس (مدارک تأیید) در ذخیره‌گاه **خصوصی** و جدا از رسانه عمومی‌اند.

---
## ۲. جدول‌های پایه (کشور، زبان، جغرافیا، آدرس)

> **قانون ثابت پروژه:** هیچ کشور، زبان، شهر یا دسته‌بندی در کد نوشته نمی‌شود. همه جدول‌اند و از پنل ادمین مدیریت می‌شوند.

### ۲.۱ `languages` [v1]

```
id                    BIGINT PK
code                  VARCHAR(12) UNIQUE          -- fa, fa-AF, de, en, ps, tg, tr
iso639_3              CHAR(3) NULL                -- fas, prs, deu, eng ... (برای ایندکس و مدل‌های هوش مصنوعی)
name_native           VARCHAR(100)                -- فارسی، دری، Deutsch
direction             VARCHAR(3)                  -- 'ltr' | 'rtl'   CHECK
fallback_language_id  BIGINT FK -> languages NULL -- زنجیره جایگزین: fa-AF → fa → en
is_default            BOOLEAN                     -- دقیقاً یکی (P1)
default_flag          TINYINT GENERATED (IF(is_default,1,NULL)) STORED, UNIQUE
is_ui_enabled         BOOLEAN                     -- رابط سایت به این زبان ترجمه شده
is_content_enabled    BOOLEAN                     -- مالک می‌تواند پروفایل را به این زبان بنویسد
is_spoken_enabled     BOOLEAN                     -- می‌تواند «زبان‌های صحبت‌شده» انتخاب شود
sort_order            SMALLINT
is_active             BOOLEAN
created_at, updated_at
```

**چرا این شکل:**
- دری (افغانستان) کد ISO 639-1 جدا ندارد. با BCP 47 به شکل `fa-AF` ذخیره می‌شود و `iso639_3='prs'` کنارش می‌آید.
- `direction` برای راست‌به‌چپ بودن.
- `fallback_language_id`: اگر متنی به دری نبود، به فارسی و سپس انگلیسی می‌رویم. بدون این ستون، هر صفحه کد جایگزین جداگانه می‌خواهد.
- سه پرچم جدا چون «زبانی که سایت دارد»، «زبانی که پروفایل می‌گیرد» و «زبانی که مغازه صحبت می‌کند» سه مفهوم‌اند (مثلاً ترکی و پشتو را می‌توان به‌عنوان زبان صحبت‌شده ثبت کرد بدون اینکه سایت به آن‌ها ترجمه شود).

### ۲.۲ `countries` و `country_translations` [v1]

```
countries
  id, iso2 CHAR(2) UNIQUE, iso3 CHAR(3) UNIQUE
  phone_code        VARCHAR(8)          -- +49
  currency_code     CHAR(3)             -- EUR
  default_timezone  VARCHAR(50)         -- Europe/Berlin
  is_eu             BOOLEAN             -- برای مالیات در فاز مالی
  launch_status     VARCHAR(12)         -- hidden | coming_soon | live    CHECK
  sort_order, is_active, created_at, updated_at

country_translations
  id, country_id FK, language_id FK
  name  VARCHAR(120),  slug VARCHAR(160)
  UNIQUE (country_id, language_id)
  UNIQUE (language_id, slug)
```

`launch_status` اجازه می‌دهد فرانسه یا هلند «به‌زودی» باشند (صفحه و سئوی لیست انتظار) بدون اینکه بازار فعال شوند.

### ۲.۳ `administrative_areas` و `administrative_area_translations` [v1]

سلسله‌مراتب جغرافیایی. برای آلمان:

```
کشور (Germany)
 └─ ایالت/شهر-ایالت (Berlin)          level 1, type_code = 'city_state'
     └─ بزیرک (Neukölln)              level 2, type_code = 'district'
         └─ اورتسبخش (Rixdorf)        level 3, type_code = 'locality'
```

برلین هم ایالت است و هم شهر؛ برای همین یک گره از نوع `city_state` است و شهر جداگانه‌ای زیر آن ساخته نمی‌شود.

```
administrative_areas
  id, country_id FK NOT NULL
  parent_id FK -> administrative_areas NULL
  level            TINYINT
  type_code        VARCHAR(30)        -- state | city_state | city | district | locality ...
  code             VARCHAR(20) NULL   -- ISO 3166-2، مثل DE-BE
  path             VARCHAR(255)       -- مسیر مادی: '/1/5/23/'  (D6)
  center_latitude, center_longitude DECIMAL(9,6) NULL   -- مرکز نقشه
  timezone         VARCHAR(50) NULL   -- اگر خالی: از کشور
  is_searchable    BOOLEAN            -- می‌تواند صفحه سئو و فیلتر باشد
  sort_order, is_active, created_at, updated_at
  INDEX (country_id, level)
  INDEX (parent_id)
  INDEX (path)

administrative_area_translations
  id, area_id FK, language_id FK
  name VARCHAR(150), slug VARCHAR(160)
  UNIQUE (area_id, language_id)
  UNIQUE (language_id, slug)
```

**چرا `path`:** سؤال «همه مغازه‌های برلین، همراه محله‌ها» با `WHERE path LIKE '/1/5/%'` سریع و بدون بازگشت (recursive) جواب می‌گیرد. در آدرس هم فقط **عمیق‌ترین** گره ذخیره می‌شود و سطح‌های بالاتر از `path` به دست می‌آیند (به‌جای ستون‌های `level_1/2/3` نسخه ۱ که افزونه بودند).

**قاعده‌ها (برای `services.py`):**
- `path` را هنگام ساخت یا جابه‌جایی گره بازمحاسبه می‌کند (با زیردرخت).
- slug یکتا در هر زبان است. در تعارض (مثلاً «Neustadt» در چند ایالت) پسوند ایالت اضافه می‌شود: `neustadt-sachsen`.

### ۲.۴ `addresses` [v1]

```
id
country_id        FK NOT NULL
admin_area_id     FK NULL                 -- عمیق‌ترین گره شناخته‌شده
postal_code       VARCHAR(20) NULL
locality          VARCHAR(150) NULL       -- نام شهر به‌صورت متن، برای جاهایی که هنوز گره ندارند
street_name       VARCHAR(200) NULL
street_number     VARCHAR(20) NULL
address_line2     VARCHAR(200) NULL       -- ساختمان، طبقه، حیاط پشتی
extra_info        TEXT NULL
raw_address_text  TEXT NULL               -- متن ورودی مالک (برای ژئوکد مجدد)
formatted_address VARCHAR(500)            -- (D2) برای نمایش
latitude          DECIMAL(9,6) NOT NULL
longitude         DECIMAL(9,6) NOT NULL
location          POINT NOT NULL SRID 4326  -- (D1) مشتق از lat/lon، ایندکس مکانی
geocode_provider  VARCHAR(40) NULL
external_place_id VARCHAR(150) NULL
geocode_precision VARCHAR(20) NULL        -- rooftop | street | postal_code | area
validation_status VARCHAR(20) DEFAULT 'pending'   -- pending | valid | needs_review | invalid
created_at, updated_at
INDEX (country_id, admin_area_id)
INDEX (postal_code)
SPATIAL INDEX (location)
```

**تغییرات نسبت به نسخه ۱:**
- جدول `address_links` حذف شد. شعبه مستقیماً `address_id` دارد (یک راه، نه دو راه). آدرس صورتحساب در `billing_profiles` همین جدول را با `address_id` می‌گیرد.
- `address_duplicates`، فیلدهای چاپ، `deliverability_score` و `provider_response_json` به بعد رفتند (بخش ۱۱).
- `geohash` حذف شد؛ ایندکس `SPATIAL` جای آن را می‌گیرد.
- سه سطح `admin_area_level_N` حذف شد (از `path`).

**مختصات اجباری است**: هر آدرس فیزیکی باید نقطه روی نقشه داشته باشد (ایندکس مکانی MySQL ستون `NOT NULL` می‌خواهد). مغازه‌های آنلاین/سیار آدرس ندارند و با `business_branches.branch_type` مدیریت می‌شوند.

**حریم خصوصی:** نمایش دقیق یا فقط محله با `business_branches.address_display` کنترل می‌شود (کسب‌وکارهای خانگی).

**هشدار مجوز:** قبل از ذخیره نتایج یک سرویس ژئوکد، شرایط استفاده آن را بخوانید. بعضی سرویس‌ها (مثل Google) ذخیره بلندمدت داده را محدود می‌کنند و فقط `place_id` را مجاز می‌دانند. برای شروع، OpenStreetMap/Nominatim یا Photon گزینه‌های بدون این محدودیت هستند، با رعایت شرایط خودشان.

---

## ۳. کاربران، احراز هویت و حقوقی

### ۳.۱ `users` [v1]

مدل کاربر سفارشی جنگو (`AbstractBaseUser` + `PermissionsMixin`) با ایمیل به‌عنوان `USERNAME_FIELD`.

```
id, uuid CHAR(32) UNIQUE
email                 VARCHAR(254) UNIQUE        -- کوچک و trim شده
password              VARCHAR(128)               -- هش جنگو؛ برای کاربران فقط-گوگل unusable
first_name            VARCHAR(100)
last_name             VARCHAR(100)
display_name          VARCHAR(100) NULL          -- نمایش در نظرات (پیش‌فرض: نام + حرف اول فامیل)
preferred_language_id FK -> languages NULL
avatar_key            VARCHAR(255) NULL
email_verified_at     DATETIME(6) NULL
is_active, is_staff, is_superuser BOOLEAN         -- ستون‌های استاندارد جنگو
last_login            DATETIME(6) NULL
date_joined           DATETIME(6)
anonymized_at         DATETIME(6) NULL
deleted_at            DATETIME(6) NULL
created_at, updated_at
```

**حذف‌شده از نسخه ۱ و دلیل:**
- `username` (ورود با ایمیل)
- `gender`، `private_telephone` (حداقل‌سازی داده طبق GDPR؛ کاربری که فقط می‌خواهد نظر بدهد به آن‌ها نیاز ندارد)
- `is_business` (از وجود عضویت در `business_members` مشتق می‌شود، پس ذخیره‌اش تناقض‌ساز بود)
- `is_verified` (جایگزین: `email_verified_at`، با زمان تأیید)

نقش‌های ادمین (مدیر محتوا، مدیر مالی، مدیر منطقه‌ای در آینده) با **Group و Permission خود جنگو** ساخته می‌شوند. دامنه منطقه‌ای در بخش رزرو (بخش ۱۱).

### ۳.۲ `user_identities` [v1]

یک کاربر می‌تواند هم رمز داشته باشد و هم با گوگل وارد شود؛ پس ارائه‌دهنده ورود جدول جدا است (نه ستون `auth_provider` روی کاربر).

```
id, user_id FK
provider           VARCHAR(30)         -- google | apple ...
provider_user_id   VARCHAR(255)
email_at_link      VARCHAR(254) NULL
created_at, last_used_at
UNIQUE (provider, provider_user_id)
UNIQUE (user_id, provider)
```

### ۳.۳ `user_tokens` [v1]

برای تأیید ایمیل، بازیابی رمز و تغییر ایمیل. (توکن‌های **refresh** با JWT توسط کتابخانه `token_blacklist` مدیریت می‌شوند، بخش ۱۶.)

```
id, user_id FK
token_hash   CHAR(64) UNIQUE          -- SHA-256 توکن؛ خود توکن هرگز ذخیره نمی‌شود
token_type   VARCHAR(30)              -- email_verification | password_reset | email_change
new_email    VARCHAR(254) NULL        -- فقط برای email_change
expires_at   DATETIME(6)
used_at      DATETIME(6) NULL
created_at
INDEX (user_id, token_type)
INDEX (expires_at)                    -- برای پاک‌سازی دوره‌ای
```

### ۳.۴ `legal_documents` [v1]

متن‌های حقوقی نسخه‌دار. نیازی نیست متن در دیتابیس باشد؛ هش و محل ذخیره کافی است.

```
id
doc_type       VARCHAR(30)        -- terms_of_service | privacy_policy | marketing_consent
language_id    FK
version        VARCHAR(20)
content_hash   CHAR(64)
body_key       VARCHAR(255)       -- مسیر فایل متن
published_at   DATETIME(6)
is_current     BOOLEAN
UNIQUE (doc_type, language_id, version)
```

### ۳.۵ `user_consents` [v1] — فقط‌افزودنی

هر تغییر رضایت یک **ردیف جدید** است (هرگز ویرایش نمی‌شود). رضایت فعلی = آخرین ردیف هر نوع.

```
id, user_id FK
consent_type       VARCHAR(30)    -- terms | privacy | marketing_email
legal_document_id  FK NULL
is_granted         BOOLEAN
source             VARCHAR(20)    -- signup | settings | cookie_banner
ip_truncated       VARCHAR(45) NULL   -- آخرین بخش IP حذف شده
recorded_at        DATETIME(6)
INDEX (user_id, consent_type, recorded_at)
```

رضایت کوکی برای بازدیدکننده‌های بدون حساب در مرورگر نگه داشته می‌شود، نه در این جدول.

### ۳.۶ `data_subject_requests` [v1]

درخواست‌های GDPR (دسترسی، حذف، اصلاح). **درخواست‌دهنده لزوماً کاربر نیست**: مالک یک کسب‌وکار واردشده توسط ما ممکن است حساب نداشته باشد.

```
id
request_type       VARCHAR(20)        -- export | erasure | rectification | listing_removal
user_id            FK NULL
business_id        FK NULL
requester_email    VARCHAR(254)
status             VARCHAR(20)        -- received | verifying | in_progress | completed | rejected
requested_at, due_at (۳۰ روز پس از ثبت), completed_at NULL
handled_by_user_id FK NULL
note               TEXT NULL
INDEX (status, due_at)
```

---
## ۴. دسته‌بندی، تگ و کسب‌وکار

### ۴.۱ دسته‌بندی [v1]

```
business_categories
  id, code VARCHAR(80) UNIQUE           -- شناسه پایدار برای کد و API: 'dentist'
  parent_id FK NULL
  schema_org_type VARCHAR(60) NULL      -- Dentist | Restaurant | LegalService ... (سئو)
  icon VARCHAR(100) NULL, sort_order, is_active, created_at, updated_at

business_category_translations
  id, category_id FK, language_id FK
  name VARCHAR(150), description TEXT NULL, slug VARCHAR(160)
  UNIQUE (category_id, language_id)
  UNIQUE (language_id, slug)

business_category_aliases              -- مترادف‌ها برای جستجو
  id, category_id FK, language_id FK, alias VARCHAR(150)
  UNIQUE (category_id, language_id, alias)
  INDEX (language_id, alias)
```

`code` و `slug` جدا شدند: `code` هرگز تغییر نمی‌کند، `slug` برای هر زبان است و می‌تواند عوض شود (با ریدایرکت). مثال مترادف‌ها: «دکتر دندان»، «دندانپزشک»، «Zahnarzt»، «dandanpezeshk».

### ۴.۲ تگ [v1]

ویژگی‌های قابل فیلتر: نوع آشپزی، حلال، گیاهی، تحویل، «فارسی‌گو»، پرداخت.

```
tags
  id, code VARCHAR(80) UNIQUE, tag_group VARCHAR(30)   -- cuisine | dietary | feature | payment | accessibility
  icon NULL, sort_order, is_active, created_at, updated_at

tag_translations
  id, tag_id FK, language_id FK, name VARCHAR(120), slug VARCHAR(160)
  UNIQUE (tag_id, language_id)
  UNIQUE (language_id, slug)

tag_aliases
  id, tag_id FK, language_id FK, alias VARCHAR(150)
  UNIQUE (tag_id, language_id, alias)

business_tags
  id, business_id FK, tag_id FK
  UNIQUE (business_id, tag_id)
  INDEX (tag_id)
```

### ۴.۳ `businesses` [v1]

```
id, uuid CHAR(32) UNIQUE
operating_country_id   FK -> countries NOT NULL
status                 VARCHAR(20)     -- draft | pending | approved | rejected | suspended
status_changed_at      DATETIME(6)
status_reason          VARCHAR(500) NULL
operational_status     VARCHAR(25) DEFAULT 'open'   -- open | temporarily_closed | permanently_closed
source                 VARCHAR(20)     -- owner | admin_manual | import | suggestion
import_batch_id        FK -> import_batches NULL
legal_name             VARCHAR(255) NULL
price_level            TINYINT NULL    -- 1..4  CHECK
founded_year           SMALLINT NULL
approved_at            DATETIME(6) NULL
verified_at            DATETIME(6) NULL   -- (D4) نشان تأیید؛ از business_verifications مشتق
rating_sum             INT UNSIGNED DEFAULT 0   -- (D3)
review_count           INT UNSIGNED DEFAULT 0   -- (D3)
average_rating         DECIMAL(3,2) GENERATED (IF(review_count=0, 0, ROUND(rating_sum/review_count, 2))) STORED
deleted_at             DATETIME(6) NULL
created_at, updated_at
INDEX (status, deleted_at, operating_country_id)
INDEX (average_rating)
INDEX (import_batch_id)
```

**مهم‌ترین تصمیم‌ها:**

1. **سه پرچم هم‌پوشان نسخه ۱ (`status`، `is_verified`، `is_active`) یکی شد.** چرخه عمر کسب‌وکار فقط `status` است. «بسته شد» مفهوم جدا است (`operational_status`) چون کسب‌وکار بسته‌شده هنوز در دایرکتوری می‌ماند ولی باید علامت بخورد.
2. **کسب‌وکار بدون مالک ممکن است.** چون خودتان ۱۰۰ تا ۲۰۰ مغازه اولیه را وارد می‌کنید (راه‌حل Cold Start). `source` و `import_batch_id` منشأ داده را ثبت می‌کنند (برای اثبات مشروعیت و حذف دسته‌ای). مالک بعداً با درخواست تأیید مالکیت (`business_verifications`) ادعا می‌کند.
3. **امتیاز با `rating_sum` و `review_count`** ذخیره می‌شود نه میانگین. چون افزایش اتمی (`UPDATE ... SET rating_sum = rating_sum + 4`) در تقارن زمانی بی‌خطر است، ولی بازنویسی میانگین نتیجه را گم می‌کند.
4. `business_type` (متن آزاد، هم‌پوشان با دسته‌بندی)، `fax`، `website`، شماره‌های ثبت و مالیاتی از اینجا خارج شدند. اولی با دسته، دومی و سومی با `contact_methods`، چهارمی با `business_verifications` (دسترسی محدود).
5. وب‌سایت و شبکه‌ها در `contact_methods` هستند.

### ۴.۴ `business_translations` [v1]

```
id, business_id FK, language_id FK
name               VARCHAR(255) NOT NULL
slug               VARCHAR(160) NOT NULL
tagline            VARCHAR(255) NULL
description        TEXT NULL
meta_title         VARCHAR(160) NULL       -- اگر خالی: از قالب ساخته می‌شود
meta_description   VARCHAR(320) NULL
translation_source VARCHAR(10)             -- owner | admin | machine
is_original        BOOLEAN                 -- زبان اصلی نوشتن
original_flag      TINYINT GENERATED (IF(is_original,1,NULL)) STORED   -- P1
machine_model      VARCHAR(60) NULL
reviewed_by_owner_at DATETIME(6) NULL
search_text        MEDIUMTEXT NULL         -- (D5) سند جستجو
created_at, updated_at
UNIQUE (business_id, language_id)
UNIQUE (language_id, slug)
UNIQUE (business_id, original_flag)
FULLTEXT ft_name (name)
FULLTEXT ft_search (search_text)
```

**چرا `search_text`:** یک سند نرمال‌شده برای هر کسب‌وکار در هر زبان: نام + شعار + توضیح + نام دسته‌ها و مترادف‌ها + نام تگ‌ها + نام محله و شهر + نام غذاهای منو. این **همان متن** هم برای FULLTEXT و هم برای ساخت بردار چت RAG استفاده می‌شود (یک منبع، دو مصرف). بازسازی آن توسط کار پس‌زمینه انجام می‌شود (`search_index_status`).

**چرا `translation_source` و `is_original`:** وقتی ترجمه خودکار AI آمد، باید بدانیم کدام متن نوشته انسان است و کدام ماشین، و کدام را مالک تأیید کرده. بدون این، ترجمه ماشینی بدون علامت جای متن اصلی را می‌گیرد. این ستون‌ها همین حالا هستند تا بعداً ساختار عوض نشود.

**تغییر نام:** هنگام تغییر `slug`، آدرس قبلی در `slug_redirects` ثبت می‌شود و با 301 به آدرس جدید می‌رود (از دست ندادن رتبه گوگل).

### ۴.۵ `business_branches` و ترجمه‌ها [v1]

```
business_branches
  id, business_id FK
  address_id            FK -> addresses NULL
  branch_type           VARCHAR(10)         -- physical | online | mobile
  is_main               BOOLEAN
  main_flag             TINYINT GENERATED (IF(is_main AND deleted_at IS NULL,1,NULL)) STORED  -- P1
  address_display       VARCHAR(15) DEFAULT 'exact'   -- exact | district_only
  hours_mode            VARCHAR(20) DEFAULT 'unknown' -- regular | by_appointment | always_open | unknown
  timezone              VARCHAR(50) NULL    -- اگر خالی: از گره جغرافیایی/کشور
  is_active, deleted_at, created_at, updated_at
  UNIQUE (business_id, main_flag)
  INDEX (address_id)
  CHECK (branch_type <> 'physical' OR address_id IS NOT NULL)

business_branch_translations
  id, branch_id FK, language_id FK, name VARCHAR(255)
  UNIQUE (branch_id, language_id)

branch_service_areas                       -- برای شعبه آنلاین/سیار
  id, branch_id FK, area_id FK -> administrative_areas
  UNIQUE (branch_id, area_id)
```

مثال: یک مترجم رسمی آنلاین، یا آرایشگر سیار، شعبه `online`/`mobile` دارد و مناطق خدمت‌رسانی‌اش در `branch_service_areas` است. بنابراین در جستجوی «برلین» دیده می‌شود، بدون آدرس ساختگی.

### ۴.۶ جدول‌های ارتباطی کسب‌وکار [v1]

```
business_languages                         -- زبان‌هایی که در این کسب‌وکار صحبت می‌شود
  id, business_id FK, language_id FK
  UNIQUE (business_id, language_id)
  INDEX (language_id)

business_category_map
  id, business_id FK, category_id FK
  is_primary BOOLEAN
  primary_flag TINYINT GENERATED (IF(is_primary,1,NULL)) STORED     -- P1
  UNIQUE (business_id, category_id)
  UNIQUE (business_id, primary_flag)
  INDEX (category_id)
```

`business_languages` ارزش اصلی پروژه («پزشکی که فارسی/دری صحبت می‌کند») است و در نسخه ۱ وجود نداشت.

---

## ۵. راه‌های ارتباطی (قلب نسخه اول و نقطه درآمدزایی)

### ۵.۱ `contact_types` و ترجمه [v1]

```
contact_types
  id, code VARCHAR(40) UNIQUE        -- phone | mobile | whatsapp | telegram | email | website
                                     -- instagram | facebook | tiktok | youtube | linkedin ...
  kind                VARCHAR(10)    -- phone | email | url | handle
  url_template        VARCHAR(255) NULL   -- 'https://wa.me/{value}'
  required_feature_id FK -> features NULL -- اگر پر باشد، نمایش عمومی نیازمند این امکان است
  icon NULL, sort_order, is_active, created_at, updated_at

contact_type_translations
  id, contact_type_id FK, language_id FK, name VARCHAR(80)
  UNIQUE (contact_type_id, language_id)
```

**قلب طراحی مالی:** برای اینکه روزی «واتس‌اپ پولی» شود، فقط `required_feature_id` همین ردیف به امکان `contact.whatsapp` وصل می‌شود. هیچ کدی و هیچ ستونی عوض نمی‌شود. اکنون این ستون برای همه `NULL` است (همه رایگان). توضیح کامل در بخش ۹.

### ۵.۲ `contact_methods` [v1]

```
id
business_id    FK NOT NULL
branch_id      FK -> business_branches NULL      -- NULL = برای کل کسب‌وکار
branch_key     BIGINT GENERATED (IFNULL(branch_id,0)) STORED     -- P2
contact_type_id FK
value          VARCHAR(255)       -- نرمال‌شده: تلفن E.164، دسته‌ها با حروف کوچک، URL کامل
is_primary     BOOLEAN
primary_flag   TINYINT GENERATED (IF(is_primary,1,NULL)) STORED
is_public      BOOLEAN DEFAULT TRUE
verified_at    DATETIME(6) NULL
sort_order, created_at, updated_at
UNIQUE (business_id, branch_key, contact_type_id, value)
UNIQUE (business_id, branch_key, contact_type_id, primary_flag)
INDEX (contact_type_id, value)      -- تشخیص تکراری بودن بین کسب‌وکارها
```

**قواعد (services.py):**
- `branch_id` باید متعلق به همان `business_id` باشد (جنگو کلید خارجی ترکیبی ندارد، پس این قاعده در سرویس اجرا و در کار شبانه بررسی می‌شود).
- شماره‌ها قبل از ذخیره با کتابخانه `phonenumbers` به E.164 تبدیل می‌شوند (`+49 30 ...`).
- **نمایش عمومی = `is_public` AND امکان خریداری‌شده.** داده هرگز حذف نمی‌شود، فقط نمایش‌اش در لحظه خواندن محاسبه می‌شود.

---

## ۶. رسانه، ساعت کاری و منو

### ۶.۱ `business_media` و ترجمه [v1]

```
business_media
  id, business_id FK, branch_id FK NULL
  media_type         VARCHAR(10)       -- image | video
  purpose            VARCHAR(10)       -- logo | cover | gallery | menu | intro
  source             VARCHAR(10)       -- upload | external
  file_key           VARCHAR(255) NULL -- مسیر نسبی (نه URL کامل)؛ جابه‌جایی به S3 بدون تغییر داده
  external_url       VARCHAR(500) NULL -- فقط برای ویدیو یوتیوب و غیره
  thumbnail_key      VARCHAR(255) NULL
  mime_type          VARCHAR(80) NULL
  file_size_bytes    BIGINT NULL
  width, height      INT NULL
  duration_seconds   INT NULL
  moderation_status  VARCHAR(10) DEFAULT 'pending'   -- pending | approved | rejected
  slot_key           VARCHAR(10) GENERATED (IF(purpose IN ('logo','cover') AND deleted_at IS NULL, purpose, NULL)) STORED
  sort_order, deleted_at, created_at, updated_at
  UNIQUE (business_id, slot_key)          -- حداکثر یک لوگو و یک کاور
  INDEX (business_id, purpose)
  CHECK (file_key IS NOT NULL OR external_url IS NOT NULL)

business_media_translations
  id, media_id FK, language_id FK, alt_text VARCHAR(255), caption VARCHAR(255) NULL
  UNIQUE (media_id, language_id)
```

یک جدول به‌جای جدول‌های جدا برای تصویر و ویدیو. محدودیت تعداد از امکان‌های `media.max_images` و `media.max_videos` می‌آید (پولی شدن بدون تغییر ساختار). `alt_text` هم برای دسترسی‌پذیری و هم سئوی تصویر لازم است.

### ۶.۲ ساعت کاری [v1]

```
opening_hours
  id, branch_id FK
  day_of_week  TINYINT      -- 1=دوشنبه ... 7=یکشنبه (ISO)  CHECK 1..7
  opens_at     TIME
  closes_at    TIME         -- اگر کمتر یا مساوی opens_at باشد یعنی روز بعد (مثل کافه شبانه)
  UNIQUE (branch_id, day_of_week, opens_at)

opening_hour_exceptions
  id, branch_id FK, exception_date DATE
  is_closed BOOLEAN
  opens_at TIME NULL, closes_at TIME NULL
  reason VARCHAR(200) NULL
  UNIQUE (branch_id, exception_date)
  CHECK (is_closed OR (opens_at IS NOT NULL AND closes_at IS NOT NULL))
```

چند بازه در یک روز مجاز است (تعطیلی ظهر). عدم هم‌پوشانی بازه‌ها در `services.py` بررسی می‌شود. «اکنون باز است» با `timezone` شعبه (و اگر خالی بود، منطقه یا کشور) محاسبه می‌شود.

### ۶.۳ منو و محصول و خدمت [v1]

برای پاسخ به «غذای افغانی با این مشخصات را کجا بخرم» باید غذا و محصول ثبت شود. جدول `services` نسخه ۱ برای نوبت‌دهی بود (مدت زمان، ظرفیت) و جای این کار را نمی‌گرفت.

```
offerings
  id, business_id FK, branch_id FK NULL
  offering_kind    VARCHAR(10)           -- menu_item | product | service
  price_amount     DECIMAL(10,2) NULL
  currency_code    CHAR(3) NULL
  is_price_public  BOOLEAN DEFAULT TRUE
  is_available     BOOLEAN DEFAULT TRUE
  sort_order, is_active, deleted_at, created_at, updated_at
  INDEX (business_id, offering_kind, is_active)

offering_translations
  id, offering_id FK, language_id FK
  name VARCHAR(200), description TEXT NULL
  search_aliases VARCHAR(500) NULL      -- فقط برای جستجو: «قابلی پلو، Kabuli Palau، ghabli»
  UNIQUE (offering_id, language_id)

offering_tags
  id, offering_id FK, tag_id FK
  UNIQUE (offering_id, tag_id)
```

نام غذاها با املاهای مختلف نوشته می‌شوند (قابلی پلو / Kabuli Palau). `search_aliases` متن آزاد برای جستجو است، نه داده رابطه‌ای، و فقط به FULLTEXT و بردارها می‌رود. تعداد منو با امکان `offerings.max` محدود می‌شود.

---

## ۷. مالکیت، دسترسی و تأیید

### ۷.۱ `business_members` و `business_branch_access` [v1]

نسخه ۱ یک جدول `business_staff` داشت که `branch_id = NULL` برای مالک می‌گذاشت. در MySQL ایندکس یکتای آن اجازه ثبت **چندباره یک مالک** را می‌داد (NULL ها متفاوت‌اند). اینجا به دو جدول شکسته شد:

```
business_members
  id, business_id FK, user_id FK
  role           VARCHAR(10)       -- owner | manager | staff
  status         VARCHAR(10)       -- invited | active | removed
  invited_by_user_id FK NULL
  invited_at, accepted_at NULL
  created_at, updated_at
  UNIQUE (business_id, user_id)
  INDEX (user_id)

business_branch_access                 -- فقط برای staff: به کدام شعبه‌ها دسترسی دارد
  id, member_id FK -> business_members, branch_id FK
  UNIQUE (member_id, branch_id)
```

- `owner` و `manager` به همه شعبه‌ها دسترسی دارند. `staff` فقط شعبه‌های ثبت‌شده.
- ستون `businesses.owner_user_id` حذف شد (دو منبع حقیقت). مالک = عضوی با نقش `owner`.
- **قاعده:** هر کسب‌وکار منتشرشده با مالک دست‌کم یک عضو فعال `owner` دارد. حذف آخرین مالک رد می‌شود (در سرویس).
- نقش‌ها و دسترسی‌هایشان در کد ثابت‌اند. سطح دسترسی ظریف‌تر (RBAC کامل) وقتی نوبت‌دهی بیاید اضافه می‌شود (بخش ۱۱).

### ۷.۲ `business_verifications` و فایل‌ها [v1]

ادعای مالکیت و نشان «تأییدشده» هر دو یک فرایندند: مدرک → بررسی ادمین → نتیجه.

```
business_verifications
  id, business_id FK, requested_by_user_id FK
  purpose            VARCHAR(20)        -- ownership_claim | verified_badge
  method             VARCHAR(20)        -- email_domain | phone_callback | document | admin_visit | other
  status             VARCHAR(10)        -- pending | approved | rejected | expired | withdrawn
  legal_name_submitted VARCHAR(255) NULL
  registration_number  VARCHAR(100) NULL    -- حساس: رمزنگاری در سطح برنامه
  tax_number           VARCHAR(100) NULL    -- حساس: رمزنگاری در سطح برنامه
  evidence_note      TEXT NULL
  reviewed_by_user_id FK NULL, reviewed_at NULL, review_note TEXT NULL
  expires_at         DATETIME(6) NULL
  pending_flag       TINYINT GENERATED (IF(status='pending',1,NULL)) STORED
  created_at, updated_at
  UNIQUE (business_id, requested_by_user_id, purpose, pending_flag)   -- یک درخواست باز در هر زمان
  INDEX (status, created_at)

business_verification_files
  id, verification_id FK
  file_key VARCHAR(255)        -- ذخیره‌گاه خصوصی
  original_name VARCHAR(255), mime_type VARCHAR(80)
  uploaded_at, delete_after DATETIME(6)   -- حذف خودکار پس از بررسی (GDPR)
```

---

## ۸. نظرات و گزارش‌ها

### ۸.۱ `reviews` و `review_replies` [v1]

**اصلاح بحرانی:** در نسخه ۱ `reviews.booking_id` اجباری بود. با حذف نوبت‌دهی، **هیچ نظری قابل ثبت نبود**. ارتباط با رزرو در فاز بعد با یک migration افزایشی (`booking_id NULL`) اضافه می‌شود.

```
reviews
  id, uuid CHAR(32) UNIQUE
  business_id FK, branch_id FK NULL, user_id FK
  rating             TINYINT            -- CHECK 1..5
  comment            TEXT NULL
  comment_language_id FK NULL
  visit_date         DATE NULL
  status             VARCHAR(10)        -- pending | published | hidden | rejected
  status_changed_at  DATETIME(6)
  deleted_at         DATETIME(6) NULL
  live_key           TINYINT GENERATED (IF(deleted_at IS NULL,1,NULL)) STORED   -- P3
  created_at, updated_at
  UNIQUE (user_id, business_id, live_key)        -- یک نظر زنده برای هر کاربر در هر کسب‌وکار
  INDEX (business_id, status, created_at)

review_replies
  id, review_id FK UNIQUE, author_user_id FK
  body TEXT, language_id FK NULL
  status VARCHAR(10)                             -- published | hidden
  created_at, updated_at
```

**قواعد (services.py):**
- مالک و اعضای همان کسب‌وکار نظر نمی‌دهند.
- شمارنده‌های `businesses` (D3) در همان تراکنش تغییر وضعیت نظر با افزایش/کاهش اتمی به‌روز می‌شوند. کار شبانه آن‌ها را با شمارش واقعی تطبیق می‌دهد.
- ابتدا نظرات `pending` می‌مانند تا ادمین یا فیلتر خودکار تأیید کند. رفتار قابل تنظیم است.

### ۸.۲ `report_reasons` و `reports` [v1]

«گزارش خطا و درخواست اصلاح اطلاعات» که در نسخه ۱ جدولی نداشت. هر دو یک جدول هستند: دلیل `info_correction` همراه `proposed_value`.

```
report_reasons
  id, code VARCHAR(40) UNIQUE        -- wrong_phone | closed | fake_review | inappropriate | duplicate | info_correction | other
  applies_to VARCHAR(10)             -- business | review | media
  is_active, sort_order

report_reason_translations
  id, reason_id FK, language_id FK, name VARCHAR(150)
  UNIQUE (reason_id, language_id)

reports
  id, uuid CHAR(32) UNIQUE
  reporter_user_id   FK NULL
  reporter_email     VARCHAR(254) NULL
  business_id        FK NULL
  review_id          FK NULL
  media_id           FK NULL
  contact_method_id  FK NULL
  reason_id          FK
  message            TEXT
  proposed_value     TEXT NULL
  status             VARCHAR(12)     -- open | in_review | resolved | dismissed
  assigned_to_user_id FK NULL
  resolution_note    TEXT NULL, resolved_at NULL
  created_at, updated_at
  CHECK ((business_id IS NOT NULL) + (review_id IS NOT NULL) + (media_id IS NOT NULL) = 1)   -- P4
  CHECK (contact_method_id IS NULL OR business_id IS NOT NULL)
  INDEX (status, created_at)
  INDEX (business_id)
```

کلیدهای خارجی صریح (به‌جای `target_type + target_id`) باعث می‌شوند هیچ گزارشی به رکورد ناموجود اشاره نکند. گزارش ناشناس به محدودیت نرخ و کپچا نیاز دارد.

---
## ۹. مدل مالی و درآمدزایی (امکان‌های پولی بدون تغییر ساختار)

**هدف:** روزی که بخواهید هر امکانی (واتس‌اپ، وب‌سایت، تعداد تصویر، ویدیو، آنالیتیکس، نمایش ویژه) را پولی کنید، فقط **داده** عوض شود: ردیف‌هایی در جدول‌ها و نه ستون، نه migration و نه بازنویسی کد.

### ۹.۱ شش اصل

1. **هیچ امکان پولی‌ای به‌صورت ستون روی پلن نیست** (نسخه ۱ ستون‌هایی مثل `can_show_website`، `max_videos` داشت؛ هر امکان جدید یعنی تغییر ساختار). امکان‌ها در جدول `features` فهرست می‌شوند و مقدار هر پلن در `plan_features` است.
2. **داده هرگز با پایان اشتراک حذف نمی‌شود.** شماره واتس‌اپ ثبت‌شده می‌ماند، فقط **نمایش عمومی** آن در لحظه خواندن بر اساس دسترسی محاسبه می‌شود. اگر مشتری دوباره بخرد، همه‌چیز سر جایش است.
3. **نبودن اشتراک یعنی پلن رایگان.** برای هر کسب‌وکار ردیف «رایگان» ساخته نمی‌شود (تغییر پلن رایگان باید یک ردیف را عوض کند، نه میلیون‌ها ردیف).
4. **اولویت تعیین مقدار هر امکان برای یک کسب‌وکار** (از قوی به ضعیف):
   `override فعال` ← `پلن اشتراک فعال` ← `پلن رایگان` ← `default_value در features`
5. **قیمت‌ها جدا از پلن‌اند** ([رزرو] `plan_prices`)، پس قیمت عوض می‌شود بدون اینکه مشترکان فعلی دست بخورند.
6. **مشتریان قدیمی حفظ می‌شوند** (grandfathering) با `business_feature_overrides` و تاریخ انقضا. این بدون هیچ نوشتن کد جدید کار می‌کند.

### ۹.۲ جدول‌ها [v1]

```
features                                  -- فهرست امکان‌ها (کاتالوگ)
  id, code VARCHAR(80) UNIQUE             -- 'contact.whatsapp', 'media.max_images' ...
  value_type     VARCHAR(10)              -- boolean | integer
  default_value  VARCHAR(20)              -- مقدار پایه برای کسی که هیچ پلنی ندارد
  is_active, created_at, updated_at

feature_translations                      -- نام و توضیح برای صفحه قیمت‌ها
  id, feature_id FK, language_id FK, name VARCHAR(150), description VARCHAR(500) NULL
  UNIQUE (feature_id, language_id)

subscription_plans
  id, code VARCHAR(40) UNIQUE             -- free | premium | pro
  is_public BOOLEAN                       -- روی صفحه قیمت‌ها نمایش داده شود
  sort_order, is_active, created_at, updated_at

subscription_plan_translations
  id, plan_id FK, language_id FK, name VARCHAR(100), description VARCHAR(500) NULL
  UNIQUE (plan_id, language_id)

plan_features                             -- مقدار هر امکان در هر پلن
  id, plan_id FK, feature_id FK, value VARCHAR(20)
  UNIQUE (plan_id, feature_id)

business_feature_overrides                -- استثنا برای یک کسب‌وکار
  id, business_id FK, feature_id FK
  value VARCHAR(20)
  valid_from DATETIME(6), valid_until DATETIME(6) NULL      -- NULL = بدون انقضا
  reason VARCHAR(15)                      -- grandfathered | promo | trial | manual
  granted_by_user_id FK NULL, note VARCHAR(500) NULL
  created_at
  INDEX (business_id, feature_id, valid_until)

business_subscriptions
  id, business_id FK, plan_id FK
  status VARCHAR(12)                      -- trialing | active | past_due | cancelled | expired
  started_at DATETIME(6)
  current_period_end DATETIME(6) NULL
  cancel_at_period_end BOOLEAN DEFAULT FALSE
  external_provider VARCHAR(30) NULL, external_subscription_id VARCHAR(100) NULL
  live_flag TINYINT GENERATED (IF(status IN ('trialing','active','past_due'),1,NULL)) STORED
  created_at, updated_at
  UNIQUE (business_id, live_flag)         -- حداکثر یک اشتراک زنده
  INDEX (status, current_period_end)

business_stats_daily                      -- شمارنده روزانه (غیرشخصی)
  business_id FK, stat_date DATE, metric_code VARCHAR(30), count INT UNSIGNED
  PRIMARY KEY (business_id, stat_date, metric_code)
  -- metric_code: profile_view | search_impression | click_phone | click_whatsapp
  --              click_website | click_directions | click_social
```

**چرا `business_stats_daily` از روز اول:** عددهایی مثل «این ماه ۱۲۰ نفر روی واتس‌اپ شما کلیک کردند» **قوی‌ترین دلیل خرید اشتراک** هستند و فقط وقتی قابل نمایش‌اند که از اول جمع شده باشند. فقط شمارنده نگه داشته می‌شود (بدون IP و بدون ردیابی شخص)، پس داده شخصی نیست. نوشتن مستقیم روی هر نمایش صفحه ردیف داغ می‌سازد؛ شمارنده‌ها در Redis جمع و دوره‌ای دسته‌ای نوشته می‌شوند.

### ۹.۳ الگوریتم محاسبه دسترسی (در `services/entitlements.py`)

```
effective(business, feature):
    1. override = ردیف business_feature_overrides با valid_from <= اکنون < valid_until (یا NULL)
       → اگر هست، مقدارش
    2. plan = پلن اشتراک زنده business (یا پلن 'free' اگر اشتراکی نیست)
       plan_features(plan, feature) → اگر هست، مقدارش
    3. وگرنه features.default_value
```

نتیجه برای هر کسب‌وکار کش می‌شود و با تغییر پلن، override یا انقضا ابطال می‌شود. ایندکس جستجو هم `ranking_boost` را هنگام ساخت سند می‌گیرد، نه در هر پرس‌وجو.

**نمایش یک راه ارتباطی** = `contact_methods.is_public` AND (`contact_types.required_feature_id` خالی است OR `effective(business, آن امکان)` = true).

### ۹.۴ نمونه کامل: «واتس‌اپ را پولی می‌کنم» (سال ۲۰۲۷)

| گام | کار | نوع تغییر |
|---|---|---|
| ۱ | در `features` ردیف `contact.whatsapp` (boolean) از ابتدا هست و `default_value = true` | از قبل |
| ۲ | در `contact_types` ردیف `whatsapp`، ستون `required_feature_id` به این امکان وصل می‌شود | **داده** (یک UPDATE) |
| ۳ | `default_value` امکان به `false` تغییر می‌کند و در `plan_features` برای پلن premium مقدار `true` | **داده** |
| ۴ | کسب‌وکارهای فعلی: برای هر کدام یک `business_feature_overrides` با `reason='grandfathered'` و `valid_until = ۶ ماه بعد` (اسکریپت مدیریتی) | **داده** |
| ۵ | قبل از انقضا ایمیل «واتس‌اپ شما به‌زودی پنهان می‌شود، با اشتراک نگه دارید» | کد ایمیل |
| ۶ | بعد از انقضا واتس‌اپ فقط در صفحه عمومی پنهان می‌شود و تلفن همچنان دیده می‌شود. داده مالک سالم می‌ماند | خودکار |

نه ستونی اضافه شد، نه جدولی عوض شد و نه کد نمایش.

**توصیه تجاری (تصمیم با شماست):** **تلفن و آدرس را هرگز پولی نکنید.** ارزش دایرکتوری برای بازدیدکننده همین‌هاست و بازدیدکننده‌ای که شماره پیدا نکند دیگر برنمی‌گردد. بهتر است پولی‌ها «افزونه» باشند: واتس‌اپ/شبکه‌ها، تصویر و ویدیو بیشتر، آنالیتیکس، نمایش ویژه در بالای نتایج، نشان تأیید، چند شعبه، پاسخ به نظرات. فقط با داده واقعی از `business_stats_daily` تصمیم بگیرید کدام را پولی کنید.

### ۹.۵ کاتالوگ اولیه امکان‌ها (پیشنهاد، همه قابل تغییر از ادمین)

| code | نوع | مقدار پایه (رایگان) | کاربرد |
|---|---|---|---|
| `contact.whatsapp` | boolean | true | نمایش واتس‌اپ |
| `contact.social` | boolean | true | اینستاگرام، تلگرام، فیسبوک و غیره |
| `contact.website` | boolean | true | وب‌سایت |
| `media.max_images` | integer | 5 | سقف تصویر |
| `media.max_videos` | integer | 0 | سقف ویدیو |
| `offerings.max` | integer | 20 | سقف آیتم منو/محصول |
| `branches.max` | integer | 1 | سقف شعبه |
| `review.reply` | boolean | true | پاسخ به نظرات |
| `analytics.view` | boolean | false | دیدن آمار |
| `listing.boost` | integer | 0 | ضریب افزایش رتبه در جستجو |
| `listing.featured` | boolean | false | حق خرید جایگاه ویژه |

### ۹.۶ جدول‌های مالی کامل [رزرو — فاز پرداخت]

این‌ها از همین حالا **طراحی شده‌اند** تا هیچ چیز بازطراحی نشود، ولی در اولین migration ساخته نمی‌شوند. (پرداخت آنلاین در فاز ۲ است.)

```
plan_prices                               -- قیمت‌ها جدا از پلن، با تاریخچه
  id, plan_id FK, currency_code CHAR(3)
  billing_interval VARCHAR(10)            -- month | year
  amount_net DECIMAL(10,2)                -- بدون مالیات
  valid_from, valid_to NULL
  provider_price_id VARCHAR(100) NULL
  -- business_subscriptions.plan_price_id FK NULL با migration افزایشی افزوده می‌شود

billing_profiles                          -- اطلاعات صورتحساب هر کسب‌وکار
  id, business_id FK UNIQUE
  billing_name VARCHAR(255), address_id FK -> addresses
  country_id FK, vat_id VARCHAR(30) NULL, vat_id_validated_at NULL
  billing_email VARCHAR(254)

invoice_number_sequences                  -- شماره‌گذاری پیوسته و بدون فاصله
  series VARCHAR(10), fiscal_year SMALLINT, last_number INT
  PRIMARY KEY (series, fiscal_year)

invoices                                  -- بعد از صدور تغییرناپذیر
  id, invoice_number VARCHAR(30) UNIQUE
  invoice_type VARCHAR(12)                -- invoice | credit_note
  corrects_invoice_id FK NULL             -- اصلاح فقط با صدور سند اعتباری، نه ویرایش
  business_id FK, billing_name, billing_address_snapshot JSON, vat_id NULL   -- عکس لحظه صدور
  currency_code CHAR(3)
  total_net, total_tax, total_gross DECIMAL(12,2)
  tax_treatment VARCHAR(25)               -- standard | reverse_charge | exempt_small_business
  status VARCHAR(10)                      -- draft | issued | paid | void
  issued_at, due_at NULL, paid_at NULL, pdf_key VARCHAR(255) NULL

invoice_lines
  id, invoice_id FK, description VARCHAR(255)
  quantity DECIMAL(10,2), unit_net DECIMAL(10,2), tax_rate_percent DECIMAL(5,2)
  line_net, line_tax DECIMAL(12,2)
  plan_id FK NULL

payments
  id, invoice_id FK, provider VARCHAR(30), provider_payment_id VARCHAR(100)
  amount DECIMAL(12,2), currency_code CHAR(3)
  status VARCHAR(12)                      -- pending | succeeded | failed | refunded
  paid_at NULL, created_at
  UNIQUE (provider, provider_payment_id)

payment_webhook_events                    -- جلوگیری از پردازش دوباره رویداد
  id, provider VARCHAR(30), event_id VARCHAR(100)
  payload JSON, received_at, processed_at NULL
  UNIQUE (provider, event_id)

featured_placements                       -- جایگاه ویژه
  id, business_id FK
  scope_type VARCHAR(10)                  -- global | country | area | category
  country_id FK NULL, area_id FK NULL, category_id FK NULL    -- مطابق scope_type (CHECK)
  starts_at, ends_at, position TINYINT
  source VARCHAR(15)                      -- subscription | purchase | admin
  status VARCHAR(10)                      -- scheduled | active | ended
  INDEX (scope_type, status, starts_at, ends_at)
```

**چند هشدار که باید پیش از اولین فاکتور با مشاور مالیاتی (Steuerberater) روشن شود:**
- اینکه به‌عنوان **Kleinunternehmer** (معافیت کوچک‌کار، §19 UStG) فعالیت می‌کنید یا نه، روی فاکتور و `tax_treatment` اثر می‌گذارد.
- شماره‌گذاری پیوسته فاکتور، نگهداری قانونی و تغییرناپذیری. این جدول‌ها برای آن طراحی شده‌اند، ولی صحت حقوقی آن را من تأیید نمی‌کنم.
- مالیات در فروش به کسب‌وکارهای کشورهای دیگر اتحادیه اروپا (reverse charge).
- بهتر است **ارائه‌دهنده پرداخت** (مثل Stripe) صورتحساب و مالیات را برایتان مدیریت کند تا حجم این بخش کمتر شود. این تصمیم در مرحله پرداخت بررسی می‌شود.

---

## ۱۰. جستجو، سئو، ممیزی و سیستم [v1]

### ۱۰.۱ `search_index_status`

رد وضعیت ایندکس کردن هر رکورد در Qdrant و FULLTEXT (برای چت RAG و جستجو):

```
id
entity_type      VARCHAR(20)          -- business | offering
entity_id        BIGINT
language_id      FK
embedding_model  VARCHAR(80)          -- bge-m3 | ... (برای مقایسه مدل‌ها)
content_hash     CHAR(64)             -- اگر محتوا عوض نشده، دوباره بردار ساخته نمی‌شود
status           VARCHAR(10)          -- pending | indexed | stale | failed
indexed_at       DATETIME(6) NULL
attempts         SMALLINT DEFAULT 0
error_message    VARCHAR(500) NULL
created_at, updated_at
UNIQUE (entity_type, entity_id, language_id, embedding_model)
INDEX (status, updated_at)
```

`entity_id` کلید خارجی ندارد (چندریخت)؛ این جدول **مشتق و قابل بازسازی** است، پس کار شبانه رکوردهای یتیم را پاک می‌کند.

### ۱۰.۲ `search_query_log`

برای دانستن «مردم چه چیزی جستجو می‌کنند و چه چیزی پیدا نمی‌کنند» (مثلاً جستجوی بدون نتیجه). **بدون `user_id` و بدون IP.**

```
id
query_text       VARCHAR(300)
language_id      FK NULL
country_id       FK NULL
area_id          FK NULL
results_count    INT
source           VARCHAR(12)          -- search_box | chat
clicked_business_id FK NULL
created_at
INDEX (created_at)
INDEX (results_count, created_at)
```

کاربران ممکن است در جستجو اطلاعات شخصی تایپ کنند. پس نگهداری **۹۰ روز** (پیشنهاد، با بازبینی حقوقی) و سپس حذف خودکار.

### ۱۰.۳ `slug_redirects`

```
id
entity_type  VARCHAR(20)      -- business | category | area | tag | country
entity_id    BIGINT
language_id  FK
old_slug     VARCHAR(160)
created_at
UNIQUE (entity_type, language_id, old_slug)
```

با تغییر نام یا slug، آدرس قدیمی با 301 به جدید می‌رود. بدون آن، لینک‌های اشتراک‌گذاری‌شده و رتبه گوگل از بین می‌روند.

### ۱۰.۴ `audit_logs` — فقط‌افزودنی

```
id
actor_user_id  FK NULL
actor_type     VARCHAR(10)        -- user | admin | system
action         VARCHAR(60)        -- business.approve | review.hide | contact.update ...
entity_type    VARCHAR(60)
entity_id      BIGINT NULL
changes        JSON NULL          -- مقدار قبل و بعد (فقط فیلدهای تغییر کرده)
ip_truncated   VARCHAR(45) NULL
created_at
INDEX (entity_type, entity_id, created_at)
INDEX (actor_user_id, created_at)
INDEX (created_at)
```

کاربر دیتابیس برنامه روی این جدول فقط `INSERT` و `SELECT` دارد (نه `UPDATE`/`DELETE`). نگهداری پیشنهادی ۱ سال (با بازبینی حقوقی).

### ۱۰.۵ `import_batches`

منشأ داده واردشده دستی یا انبوه:

```
id, name VARCHAR(150)
source_description VARCHAR(500)
source_url VARCHAR(500) NULL
legal_basis_note TEXT                -- چرا و با چه مبنایی این داده منتشر می‌شود
imported_by_user_id FK
row_count INT
created_at
rolled_back_at DATETIME(6) NULL      -- امکان حذف کل دسته در صورت شکایت یا اشتباه
```

---

## ۱۱. جدول‌های آینده [رزرو]

این‌ها ساخته نمی‌شوند ولی ساختار فعلی با آن‌ها سازگار است:

| گروه | جدول‌ها | نکته اتصال |
|---|---|---|
| نوبت‌دهی | `booking_services` (مدت، ظرفیت)، `staff_schedules`، `bookings`، `booking_status_history` | `reviews.booking_id NULL` با migration افزایشی. جدول `opening_hours` بدون تغییر می‌ماند |
| سطح دسترسی ظریف | `permissions`، `role_permissions` | `business_members.role` به جدول نقش وصل می‌شود |
| مدیران منطقه‌ای/محتوا/مالی | `staff_assignments` (user_id، scope_type، scope_id) | محدوده بر پایه کشور یا گره جغرافیایی. نقش‌ها از Group جنگو |
| تعطیلات رسمی | `public_holidays` (country_id، area_id، تاریخ) + ترجمه | تعطیلات آلمان بر اساس ایالت فرق دارد |
| چت RAG | `chat_sessions`، `chat_messages` | فقط در صورت نیاز به ذخیره گفتگو؛ داده شخصی است و نگهداری محدود می‌خواهد |
| تکراری‌ها | `duplicate_candidates` (کسب‌وکار A، B، امتیاز، وضعیت) | ورودی: شماره و دامنه یکسان (ایندکس `contact_methods(contact_type_id, value)` آماده است) |
| ترجمه خودکار | `translation_jobs` | `business_translations.translation_source`/`machine_model` از قبل آماده است |
| اعلان‌ها | `notifications`، `email_log` | |
| مالی | بخش ۹.۶ | |

---
## ۱۲. قواعدی که دیتابیس نمی‌تواند اجرا کند (مسئولیت `services.py` و کار شبانه)

هر قاعده یک **مالک** دارد و یک **بررسی شبانه** که ناسازگاری را پیدا و گزارش می‌کند.

| # | قاعده | مالک | بررسی شبانه |
|---|---|---|---|
| R1 | `contact_methods.branch_id` متعلق به همان `business_id` است | `businesses.services` | شمارش ردیف‌های ناسازگار |
| R2 | هر کسب‌وکار منتشرشده با مالک، دست‌کم یک `owner` فعال دارد | `members.services` | بله |
| R3 | `business_members.role='staff'` دست‌کم یک `business_branch_access` دارد | `members.services` | بله |
| R4 | بازه‌های `opening_hours` یک شعبه در یک روز هم‌پوشان نیستند | `hours.services` | بله |
| R5 | مالک و اعضای یک کسب‌وکار برای آن نظر نمی‌دهند | `reviews.services` | بله |
| R6 | `businesses.rating_sum/review_count` برابر نظرات `published` است | `reviews.services` | **تطبیق و اصلاح** |
| R7 | `administrative_areas.path` با زنجیره `parent_id` یکی است | `core.services` | بله |
| R8 | `addresses.location` با `latitude/longitude` یکی است | `core.services` | بله |
| R9 | سقف تعداد تصویر، ویدیو، شعبه و آیتم منو از `effective(...)` می‌آید | `entitlements` | — |
| R10 | `business_translations.search_text` با محتوای فعلی هم‌خوان است (هش) | `search.tasks` | بله |
| R11 | هر کسب‌وکار `approved` دست‌کم یک ترجمه و یک دسته اصلی دارد | `businesses.services` | بله |
| R12 | هر slug در هر زبان یکتا است و تغییرش ردیف ریدایرکت می‌سازد | `core.services` | بله |
| R13 | نظر `published` فقط برای کسب‌وکار `approved` است | `reviews.services` | بله |
| R14 | `verified_at` فقط با تأیید معتبر و بدون انقضا پر است | `verification.services` | بله |
| R15 | کاربر حذف‌شده هیچ نشانه شخصی ندارد (ایمیل و نام پاک) | `users.services` | بله |
| R16 | فاکتور صادرشده تغییر نمی‌کند (فاز مالی) | `billing.services` + مجوز دیتابیس | — |

---

## ۱۳. ثبت ضدنرمال‌سازی‌های عمدی (D1 تا D7)

هر ستون «کپی» باید منبع حقیقت، به‌روزکننده و راه تشخیص خرابی داشته باشد. چیزی که فهرست نشده، ضدنرمال نیست و نباید باشد.

| کد | ستون | منبع حقیقت | به‌روزکننده | چرا |
|---|---|---|---|---|
| D1 | `addresses.location` | `latitude`, `longitude` | `Address.save()` | ایندکس مکانی |
| D2 | `addresses.formatted_address` | اجزای آدرس | `Address.save()` | نمایش سریع |
| D3 | `businesses.rating_sum`، `review_count` | `reviews` منتشرشده | افزایش/کاهش اتمی در سرویس نظر | مرتب‌سازی و نمایش سریع بدون شمارش |
| D4 | `businesses.verified_at` | `business_verifications` | سرویس تأیید و کار انقضا | نشان روی هر کارت |
| D5 | `business_translations.search_text` | ترجمه‌ها، دسته، تگ، محله، منو | کار پس‌زمینه | FULLTEXT و بردار |
| D6 | `administrative_areas.path` | زنجیره `parent_id` | سرویس جغرافیا | پرس‌وجوی زیردرخت |
| D7 | `business_stats_daily.count` | رویدادهای واقعی | دسته‌ای از Redis | آمار و فروش؛ داده تجمیعی غیرشخصی |

ستون‌های `*_flag`، `branch_key`، `live_key`، `average_rating` ستون‌های **محاسبه‌شده** هستند. دیتابیس خودش آن‌ها را می‌سازد و نمی‌توانند ناسازگار شوند، پس ضدنرمال محسوب نمی‌شوند.

---

## ۱۴. GDPR و داده شخصی

> این بخش طراحی فنی است و **مشاوره حقوقی نیست**. مبنای قانونی و مدت‌های نگهداری «پیشنهادند» و پیش از انتشار باید یک متخصص حقوق داده آن‌ها را تأیید کند.

| داده | جدول | مبنای قانونی (پیشنهاد) | نگهداری (پیشنهاد) | حذف |
|---|---|---|---|---|
| حساب کاربر | `users`، `user_identities` | قرارداد | تا حذف حساب | **ناشناس‌سازی** (ایمیل → `deleted-<id>@invalid`، نام‌ها پاک، هویت‌ها و توکن‌ها حذف) |
| رضایت‌ها | `user_consents` | الزام قانونی (اثبات رضایت) | مدت مرتبط با اثبات | فقط‌افزودنی؛ پس از ناشناس‌سازی بدون IP |
| نظرات | `reviews` | قرارداد / منافع مشروع | تا حذف | کاربر انتخاب می‌کند: حذف نظر یا ناشناس‌ماندن |
| **کسب‌وکارهای تک‌نفره واردشده توسط ما** | `businesses`، `contact_methods` ... | **منافع مشروع (Art. 6(1)(f))** + اطلاع‌رسانی (Art. 14) | تا اعتراض | **درخواست حذف** از `data_subject_requests` با `listing_removal`؛ منشأ در `import_batches` |
| مدارک تأیید | `business_verification_files` | رضایت/قرارداد | **پس از تصمیم، حداکثر ۹۰ روز** | حذف خودکار با `delete_after` |
| شمارنده‌ها | `business_stats_daily` | منافع مشروع | نامحدود | غیرشخصی |
| جستجوها | `search_query_log` | منافع مشروع | ۹۰ روز | حذف خودکار |
| ممیزی | `audit_logs` | منافع مشروع/الزام | ۱ سال | حذف خودکار |
| توکن‌ها | `user_tokens` | قرارداد | تا انقضا | کار پاک‌سازی |

**نکته مهم:** نام، شماره و آدرس یک پزشک یا وکیل تک‌نفره **داده شخصی** است، حتی اگر عمومی باشد. وارد کردن دستی ۱۰۰ تا ۲۰۰ کسب‌وکار (راه‌حل Cold Start) به مبنای قانونی، اطلاع‌رسانی به صاحب و یک مسیر ساده حذف نیاز دارد. ساختار این کار (`source`، `import_batches`، `data_subject_requests`) آماده است. **متن و فرایند** باید با مشاور تدوین شود.

هاست و ذخیره‌گاه در آلمان/اتحادیه اروپا (Hetzner) انتخاب شده تا انتقال داده به خارج از اتحادیه مطرح نشود.

---

## ۱۵. سناریوهای آینده: «چه چیزی عوض می‌شود؟»

این جدول اصلی‌ترین تضمین طراحی است. ستون سوم می‌گوید هر تغییر چه نوعی دارد: **داده** (فقط ردیف)، **افزایشی** (جدول/ستون جدید، بدون دست‌زدن به موجود) یا **کد**.

| # | سناریو | تغییر | نوع |
|---|---|---|---|
| ۱ | افزودن فرانسه، سوئد، هلند | ردیف در `countries`، ترجمه‌ها و `administrative_areas`؛ `launch_status` | داده |
| ۲ | کشوری با سطح‌های اداری متفاوت (مثلاً بریتانیا با county) | `level` و `type_code` آزادند | داده |
| ۳ | زبان جدید رابط (ترکی) | ردیف در `languages` + ترجمه‌ها | داده |
| ۴ | زبان جدید فقط برای «زبان صحبت‌شده» (پشتو) | `is_spoken_enabled` | داده |
| ۵ | تاجیکی با خط سیریلیک | زبان `tg`، slug لاتین، قانون نرمال‌سازی سیریلیک در سرویس | داده + کد |
| ۶ | نوع تماس جدید (Signal) | ردیف در `contact_types` | داده |
| ۷ | دسته، تگ، دلیل گزارش جدید | ردیف | داده |
| ۸ | **پولی شدن واتس‌اپ** | بخش ۹.۴ | داده |
| ۹ | امکان پولی جدید (مثلاً سقف ویدیو) | ردیف در `features` و `plan_features` | داده |
| ۱۰ | تغییر قیمت پلن | ردیف جدید در `plan_prices`؛ مشترکان قدیمی سر جایشان | داده |
| ۱۱ | تخفیف یا ماه رایگان برای یک مغازه | `business_feature_overrides` | داده |
| ۱۲ | افزودن نوبت‌دهی | جدول‌های بخش ۱۱ + `reviews.booking_id NULL` | افزایشی |
| ۱۳ | ترجمه خودکار AI | ردیف در `business_translations` با `translation_source='machine'` | داده + کد |
| ۱۴ | چت RAG | `search_index_status` و Qdrant؛ `search_text` موجود است | افزایشی |
| ۱۵ | انتقال رسانه از دیسک به S3 | `file_key` نسبی است؛ فقط backend ذخیره‌سازی عوض می‌شود | کد/پیکربندی |
| ۱۶ | جدا کردن یک ماژول به میکروسرویس | مرزها: `reviews`، `search`، `billing` از `businesses` فقط با id استفاده می‌کنند؛ این کلیدهای خارجی نقطه برش‌اند | برنامه‌ریزی |
| ۱۷ | تغییر نام کسب‌وکار | `slug_redirects` | خودکار |
| ۱۸ | کسب‌وکار آنلاین یا سیار | `branch_type` + `branch_service_areas` | داده |
| ۱۹ | مالک آدرس خانگی را مخفی می‌خواهد | `address_display='district_only'` | داده |
| ۲۰ | دو مالک برای یک کسب‌وکار | چند ردیف `owner` | داده |
| ۲۱ | زنجیره ۲۰ شعبه‌ای | `branches.max` در پلن | داده |
| ۲۲ | مدیر منطقه‌ای یا مدیر مالی | Group جنگو + `staff_assignments` | افزایشی |
| ۲۳ | ارز غیر از یورو | `currency_code` روی قیمت‌ها و منو | داده |
| ۲۴ | حذف حساب کاربر | ناشناس‌سازی؛ `users` ردیف را نگه می‌دارد تا کلیدهای خارجی نشکنند | کد |
| ۲۵ | شکایت مالک مغازه واردشده | `listing_removal` و بازگردانی دسته‌ای از `import_batches` | داده |
| ۲۶ | شعبه جدید برای مغازه موجود | ردیف | داده |
| ۲۷ | حذف یا غیرفعال کردن یک زبان | `is_active=false`؛ داده ترجمه می‌ماند | داده |

---

## ۱۶. جدول‌هایی که کتابخانه‌ها می‌سازند (در `ERD` نیستند)

| جدول‌ها | از کجا |
|---|---|
| `django_migrations`، `django_content_type`، `django_admin_log`، `django_session` | خود جنگو (ادمین از نشست استفاده می‌کند، API از JWT) |
| `auth_group`، `auth_permission`، `auth_group_permissions`، `users_groups`، `users_user_permissions` | سامانه مجوز جنگو (نام دو جدول آخر از نام برنامه کاربر می‌آید) |
| `token_blacklist_outstandingtoken`، `token_blacklist_blacklistedtoken` | `djangorestframework-simplejwt` برای ابطال refresh token |

---

## ۱۷. داده نمونه (همه افراد و نشانی‌ها **ساختگی** هستند)

### `languages`

| id | code | iso639_3 | name_native | direction | fallback | is_default | ui | content | spoken |
|---|---|---|---|---|---|---|---|---|---|
| 1 | fa | fas | فارسی | rtl | 4 | 0 | 1 | 1 | 1 |
| 2 | fa-AF | prs | دری | rtl | 1 | 0 | 1 | 1 | 1 |
| 3 | de | deu | Deutsch | ltr | 4 | 0 | 1 | 1 | 1 |
| 4 | en | eng | English | ltr | NULL | 1 | 1 | 1 | 1 |
| 5 | ps | pus | پښتو | rtl | 4 | 0 | 0 | 0 | 1 |

### `countries` و `country_translations`

| id | iso2 | iso3 | phone_code | currency | timezone | is_eu | launch_status |
|---|---|---|---|---|---|---|---|
| 1 | DE | DEU | +49 | EUR | Europe/Berlin | 1 | live |

| country_id | language_id | name | slug |
|---|---|---|---|
| 1 | 1 | آلمان | alman |
| 1 | 2 | المان | alman |
| 1 | 3 | Deutschland | deutschland |
| 1 | 4 | Germany | germany |

### `administrative_areas` و ترجمه‌ها

| id | country | parent | level | type_code | code | path |
|---|---|---|---|---|---|---|
| 1 | 1 | NULL | 1 | city_state | DE-BE | /1/ |
| 2 | 1 | 1 | 2 | district | NULL | /1/2/ |
| 3 | 1 | 1 | 2 | district | NULL | /1/3/ |

| area_id | language_id | name | slug |
|---|---|---|---|
| 1 | 3 | Berlin | berlin |
| 1 | 1 | برلین | berlin |
| 2 | 3 | Neukölln | neukoelln |
| 2 | 1 | نویکلن | neukoelln |
| 3 | 3 | Charlottenburg-Wilmersdorf | charlottenburg-wilmersdorf |

### `addresses`

| id | country | admin_area | postal | street | no. | lat | lon |
|---|---|---|---|---|---|---|---|
| 1 | 1 | 2 | 12043 | Beispielstraße | 12 | 52.480000 | 13.438000 |
| 2 | 1 | 3 | 10625 | Musterweg | 5 | 52.507000 | 13.315000 |

### `users`

| id | email | first_name | last_name | email_verified_at | is_staff |
|---|---|---|---|---|---|
| 1 | hamid@example.com | حمید | نمونه | 2026-12-01 | 0 |
| 2 | sara@example.com | سارا | نمونه | 2026-12-01 | 0 |
| 3 | admin@example.com | ادمین | سیستم | 2026-12-01 | 1 |

### دسته‌ها، تگ‌ها

| business_categories | code | schema_org_type |
|---|---|---|
| 1 | restaurant | Restaurant |
| 2 | dentist | Dentist |

| category_id | language_id | name | slug |
|---|---|---|---|
| 1 | 1 | رستوران | restaurant |
| 1 | 3 | Restaurant | restaurant |
| 2 | 1 | دندانپزشک | dandanpezeshk |
| 2 | 3 | Zahnarzt | zahnarzt |

| tags | code | tag_group |
|---|---|---|
| 1 | cuisine_afghan | cuisine |
| 2 | halal | dietary |

### `businesses`

| id | country | status | operational | source | import_batch | rating_sum | review_count | average_rating |
|---|---|---|---|---|---|---|---|---|
| 1 | 1 | approved | open | owner | NULL | 5 | 1 | 5.00 |
| 2 | 1 | approved | open | admin_manual | 1 | 0 | 0 | 0.00 |

کسب‌وکار ۲ **مالک ندارد** (واردشده توسط ادمین، در انتظار ادعای مالکیت).

### `business_translations`

| business_id | language_id | name | slug | source | is_original |
|---|---|---|---|---|---|
| 1 | 2 | باغ بالا | bagh-e-bala | owner | 1 |
| 1 | 3 | Bagh-e Bala | bagh-e-bala | owner | 0 |
| 2 | 1 | دکتر نمونه، دندانپزشکی | dr-nemune-zahnarztpraxis | admin | 1 |
| 2 | 3 | Zahnarztpraxis Dr. Nemune | zahnarztpraxis-dr-nemune | admin | 0 |

(تکرار slug `bagh-e-bala` برای دو زبان **مجاز** است، چون یکتایی بر پایه `(language_id, slug)` است.)

### شعبه‌ها، زبان‌ها، دسته و تگ

| business_branches | business | address | type | is_main | address_display |
|---|---|---|---|---|---|
| 1 | 1 | 1 | physical | 1 | exact |
| 2 | 2 | 2 | physical | 1 | exact |

| business_languages | |
|---|---|
| 1 | fa-AF, de |
| 2 | fa, de, en |

| business_category_map | business | category | is_primary |
|---|---|---|---|
| | 1 | 1 | 1 |
| | 2 | 2 | 1 |

| business_tags | business | tag |
|---|---|---|
| | 1 | cuisine_afghan |
| | 1 | halal |

### تماس‌ها (قبل از پولی شدن)

| contact_types | code | kind | required_feature |
|---|---|---|---|
| 1 | phone | phone | NULL |
| 2 | whatsapp | phone | NULL |
| 3 | instagram | url | NULL |

| contact_methods | business | branch | type | value | is_primary |
|---|---|---|---|---|---|
| 1 | 1 | NULL | phone | +493012345678 | 1 |
| 2 | 1 | NULL | whatsapp | +4915112345678 | 1 |
| 3 | 1 | NULL | instagram | https://www.instagram.com/baghebala.example | 1 |
| 4 | 2 | 2 | phone | +493098765432 | 1 |

### منو

| offerings | business | kind | price | currency |
|---|---|---|---|---|
| 1 | 1 | menu_item | 12.50 | EUR |

| offering_id | language_id | name | search_aliases |
|---|---|---|---|
| 1 | 2 | قابلی پلو | قابلی پلو، Kabuli Palau، kabuli palaw |
| 1 | 3 | Kabuli Palau | قابلی پلو |

(برچسب `halal` به این آیتم در `offering_tags` وصل است.)

### عضویت و نظر

| business_members | business | user | role | status |
|---|---|---|---|---|
| 1 | 1 | 1 | owner | active |

| reviews | business | user | rating | status |
|---|---|---|---|---|
| 1 | 1 | 2 | 5 | published |

### مالی (پیش از و پس از پولی شدن واتس‌اپ)

| features | code | value_type | default_value |
|---|---|---|---|
| 1 | contact.whatsapp | boolean | true |

| subscription_plans | code |
|---|---|
| 1 | free |
| 2 | premium |

**در ۲۰۲۷ پس از پولی شدن** (فقط داده عوض می‌شود): `contact_types[whatsapp].required_feature_id = 1`، `features[1].default_value = false`، `plan_features(premium, 1) = true`، و برای کسب‌وکار ۱:

| business_feature_overrides | business | feature | value | valid_until | reason |
|---|---|---|---|---|---|
| 1 | 1 | 1 | true | 2027-06-30 | grandfathered |

---

## ۱۸. تغییرات نسبت به نسخه ۱ (جدول‌به‌جدول)

| جدول نسخه ۱ | در نسخه ۲ | دلیل |
|---|---|---|
| `Countries` | بدون `name`؛ `country_translations`، `launch_status`، `is_eu` | چندزبانه بودن نام؛ کشورهای «به‌زودی» |
| `AdministrativeAreas` | + ترجمه و slug، `path`، `type_code`، مرکز نقشه | نام‌های چندزبانه و پرس‌وجوی سریع |
| `Addresses` | کوچک‌تر؛ فقط `admin_area_id` عمیق‌ترین؛ بدون geohash، چاپ، امتیاز، JSON | حذف افزونگی و پیچیدگی غیرضروری |
| `AddressLinks` | **حذف** | دو راه برای یک اتصال |
| `AddressDuplicates` | به بعد | زود است؛ تشخیص تکراری در سطح کسب‌وکار مهم‌تر است |
| `Users` | بدون `username`، `gender`، `private_telephone`، `is_business` | حداقل‌سازی داده |
| `UserTokens` | `token_hash` (هش) | امنیت |
| `UserConsents` | فقط‌افزودنی + `legal_documents` | اثبات رضایت با نسخه متن |
| — | `user_identities`، `data_subject_requests` | ورود با گوگل؛ GDPR |
| `Languages` | کد BCP 47، `direction`، fallback، سه پرچم | دری، راست‌به‌چپ |
| `BusinessCategories` | + `code`، `schema_org_type`؛ slug به ترجمه | سئو |
| — | `business_category_aliases`، `tags`، `tag_aliases`، `business_tags` | جستجو و RAG |
| `Businesses` | یک `status`، `operational_status`، `source`؛ شمارنده اتمی؛ بدون owner و فیلدهای حساس | بدون تناقض؛ Cold Start |
| `BusinessTranslations` | + `slug`، `search_text`، منبع ترجمه | سئو، جستجو، ترجمه ماشینی |
| `BusinessBranches` | + `branch_type`، `address_display`، `hours_mode` | آنلاین، سیار، حریم خصوصی |
| `BusinessStaff` | **دو جدول**: `business_members` + `business_branch_access` | باگ NULL در ایندکس یکتا |
| `BusinessImages`، `BusinessVideos` | **یکی**: `business_media` | محدودیت از `features` |
| — | `contact_types`، `contact_methods`، `business_languages` | خواسته شما: تماس و واتس‌اپ؛ زبان‌های صحبت‌شده |
| `Services`، `ServiceTranslations` | `offerings` (منو و محصول) | پاسخ‌گویی چت. خدمات رزرو به بخش ۱۱ |
| `Availabilities`، `AvailabilityExceptions` | `opening_hours`، `opening_hour_exceptions` | ساعت کاری، نه ظرفیت نوبت |
| `Bookings` | به بخش ۱۱ | حذف نوبت‌دهی از نسخه اول |
| `Reviews` | **بدون `booking_id` اجباری**، یکتایی، وضعیت | بدون این اصلاح هیچ نظری ثبت نمی‌شد |
| `SubscriptionPlans` | ستون‌های امکانات → `features` + `plan_features` | درآمدزایی بدون تغییر ساختار |
| `BusinessSubscriptions` | `business_subscriptions` با قید «یک اشتراک زنده» | سازگاری |
| — | `business_feature_overrides`، `business_stats_daily` | grandfathering، آمار فروش |
| — | `business_verifications`، `reports`، `slug_redirects`، `search_index_status`، `search_query_log`، `audit_logs`، `import_batches` | ثبت‌نیازهای پروپوزال و سئو |

**اصلاح یک نمونه نادرست:** نمونه `AddressDuplicates` در نسخه ۱ به `address_id = 7` اشاره می‌کرد که در نمونه وجود نداشت. با حذف جدول، مشکل برطرف شد.

---

## ۱۹. آنچه هنوز باید تست یا تأیید شود (صادقانه)

صفر شدن کامل ریسک ممکن نیست، چون سه گروه از مسائل با طراحی روی کاغذ تمام نمی‌شوند: رفتار واقعی MySQL با فارسی، تصمیم‌های حقوقی-مالی، و عملکرد با داده واقعی. برای هر کدام یک **کار تأیید** با زمان مشخص تعریف شده است:

| # | کار تأیید | اسپرینت |
|---|---|---|
| V1 | تست FULLTEXT با نمونه فارسی/دری/آلمانی (کلمات دوحرفی، نیم‌فاصله، ی/ي، ارقام) | ۲ |
| V2 | ساخت ستون‌های `GeneratedField` و قیدهای P1 تا P4 با migration جنگو روی MySQL 8 و اطمینان از رفتار | ۲ |
| V3 | تصمیم برای نقطه مکانی: **GeoDjango** یا فیلد سفارشی یا فقط `lat/lon` + bounding box. ستون‌ها در هر سه حالت یکی می‌مانند | ۲ |
| V4 | تست collation با `ü/ue`، `ß`، حروف فارسی و یکتایی slug | ۲ |
| V5 | `EXPLAIN` پرس‌وجوهای اصلی روی ۵۰ هزار کسب‌وکار ساختگی | ۵ |
| V6 | شرایط استفاده ارائه‌دهنده ژئوکد (پیش از ورود داده برلین) | قبل از E10 |
| V7 | بازبینی حقوقی: سیاست حریم، مبنای قانونی و فرایند حذف برای داده واردشده | قبل از انتشار |
| V8 | مشاور مالیاتی: Kleinunternehmer، شماره‌گذاری فاکتور، مالیات خارج از آلمان | قبل از فاز پرداخت |
| V9 | بررسی رشد حجم `business_stats_daily` و `search_query_log` و سیاست پاک‌سازی | ۹ |
