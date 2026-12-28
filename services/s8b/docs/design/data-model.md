---
team: s8b
doc: data-model
version: "0.1"
---

# طراحی داده سرویس روایت‌ها و گشت‌های مجازی (`S8B`)

این سند طراحی پایگاه داده اختصاصی سرویس `S8B` (تیم `314`) را بر اساس سند نیازمندی‌ها ([`srs.md`](../srs.md)) و قواعد فاز ۴ مشخص می‌کند. سرویس `S8B` دارای پایگاه داده PostgreSQL مستقل است و داده‌های سایر سرویس‌ها را صرفاً از طریق API یا رخدادها دریافت می‌کند.

---

## ۱. تصمیم‌های اصلی

1. **عدم نیاز به افزونه PostGIS در PostgreSQL:**
   سرویس `S8B` مسئول تحلیل‌های هندسی، مسیرهای چندضلعی، کاشی‌های برداری یا زمین‌مرجع کردن نقشه‌های قدیمی نیست (این موارد در مالکیت سرویس‌های `S1`، `S4`، `S6` و `S7` قرار دارند). در `S8B` صرفاً مختصات ساده کانون نقشه هر صحنه (`map_center_lat` و `map_center_lng` با نوع `DOUBLE PRECISION`) و زاویه‌های کروی (`yaw` و `pitch`) در گشت ۳۶۰ درجه ذخیره می‌شوند که با ستون‌های استاندارد PostgreSQL به‌طور کامل پشتیبانی می‌شوند (و در پاسخ‌های API طبق قرارداد مشترک به فرمت GeoJSON `[longitude, latitude]` برگردانده می‌شوند). بنابراین نیازی به نصب و نگهداری PostGIS وجود ندارد.

2. **راهبرد دریافت و نگهداری داده سرویس‌های دیگر (ترکیب فراخوانی زنده و Reference Snapshot در دیتابیس اختصاصی S8B):**
   * **در وضعیت پیش‌نویس (`draft`):** فهرست توقف‌های سفر اجراشده از `S2`، تاییدیه شناسه فایل‌های رسانه و صوت از `S5` و اطلاعات زنده مکان‌ها، آثار، دوره‌های تاریخی و مسیرها از `C1`، `C2`، `S1`، `S4`، `S6` و `S7` به‌صورت برخط دریافت و اعتبارسنجی می‌شوند. در جدول‌های `S8B` برای داده‌های خارجی تنها **شناسه یکتای سرویس مبدا** (مانند `author_user_id`، `place_id`، `s5_media_id` و `external_id`) **بدون کلید خارجی (FK)** نگهداری می‌شود.
   * **در لحظه انتشار (`published`) و طبق جمع‌بندی `OQ-08.1`:** برای تضمین تغییرناپذیری نسخه منتشرشده (`FR-08.1.4` و `FR-08.1.6`)، رعایت بودجه کارایی زیر ۳ ثانیه (`NFR-08.1`) و پایداری در برابر کندی یا قطعی سرویس‌های مرجع (`NFR-08.2` و `DE-08.1`)، یک خلاصه پایدار (`s8b_reference_snapshot`) در دیتابیس اختصاصی `S8B` ذخیره می‌شود. همچنین با دریافت رخدادهای تغییر/حذف (`s8b_processed_event`)، اعلان تغییر برای نویسنده (`s8b_change_notification`) بدون تغییر در نسخه منتشرشده ثبت می‌شود.
   * **رسانه‌های خام و کاشی‌های پردازش‌شده:** طبق مرز سرویس و `NFR-08.5`، فایل خام عکس، صوت و پانوراما فقط از طریق `S5` دریافت و نگهداری می‌شود و `S8B` تنها شناسه تاییدشده `S5` و مسیر کاشی‌های چندسطحی تولیدشده در فضای ذخیره اختصاصی خود را نگه می‌دارد.

3. **سیاست پشتیبان‌گیری (Backup):**
   * از پایگاه داده PostgreSQL اختصاصی `S8B` به‌صورت روزانه نسخه پشتیبان منطقی خودکار (`pg_dump`) همراه با آرشیو مداوم WAL جهت بازیابی لحظه‌ای (Point-in-Time Recovery) تهیه می‌شود.
   * از فضای ذخیره اشیاء مربوط به کاشی‌های چندسطحی پانورامای `S8B` نیز پشتیبان‌گیری دوره‌ای مجزا انجام می‌گیرد (رسانه‌های خام در `S5` پشتیبان‌گیری می‌شوند).

---

## ۲. نمودار ER

تمام نام‌گذاری‌ها با `snake_case` و پیشوند کد تیم (`s8b_`)، دارای کلید اصلی مستقل (`id`)، کلیدهای خارجی منحصراً میان جدول‌های `S8B`، نوع `TIMESTAMPTZ` برای زمان و `TEXT` برای متن‌های بلند، و تا **سطح نرمال سوم (3NF)** طراحی شده‌اند:
* گروه‌های تکراری و ویژگی‌های چندمقداری صحنه (لایه‌های فعال `S1`، آثار/اسناد `S7`، مسیرهای `S4`/`S6` و مقالات `C2`) به جدول نرمال‌شده `s8b_scene_reference` منتقل شده‌اند.
* فراداده و وضعیت پردازش هر پانوراما (`s8b_panorama`) از کاشی‌های چندسطحی آن (`s8b_panorama_tile`) تفکیک شده تا از تکرار وضعیت پردازش و محدوده زاویه در ردیف کاشی‌ها (نقض 2NF/3NF) جلوگیری شود.
* جدول `s8b_processed_event` برای تضمین تکراری‌ناپذیری (`Idempotency` در `NFR-08.3`) از جدول اعلان‌های نویسندگان (`s8b_change_notification`) جدا شده است.

```mermaid
erDiagram
    s8b_story {
        bigint id PK "NOT NULL"
        bigint author_user_id "NOT NULL, user in core (no FK)"
        bigint parent_story_id FK "NULL, previous published version"
        integer version_number "NOT NULL, >= 1"
        varchar story_type "NOT NULL: travelogue | thematic_story | virtual_tour"
        varchar title "NOT NULL"
        text summary "NULL"
        bigint origin_place_id "NULL, place in C1 (no FK)"
        bigint destination_place_id "NULL, place in C1 (no FK)"
        bigint source_trip_id "NULL, trip in S2 (no FK)"
        varchar status "NOT NULL: draft | under_review | published"
        bigint reviewer_user_id "NULL, reviewer in core (no FK)"
        text rejection_reason "NULL, set on review rejection"
        timestamptz published_at "NULL"
        timestamptz created_at "NOT NULL"
        timestamptz updated_at "NOT NULL"
    }

    s8b_scene {
        bigint id PK "NOT NULL"
        bigint story_id FK "NOT NULL"
        integer scene_order "NOT NULL, unique per story_id"
        varchar title "NOT NULL"
        text body_text "NULL"
        varchar scene_mode "NOT NULL: map_story | then_and_now | panorama_360"
        bigint place_id "NULL, place in C1 (no FK)"
        double_precision map_center_lat "NULL"
        double_precision map_center_lng "NULL"
        smallint map_zoom "NULL"
        bigint historical_period_id "NULL, period in S7 (no FK)"
        bigint old_s7_archive_id "NULL, then-photo in S7 (no FK)"
        bigint today_s5_media_id "NULL, now-photo in S5 (no FK)"
        timestamptz stop_visited_at "NULL, imported from S2"
        timestamptz created_at "NOT NULL"
        timestamptz updated_at "NOT NULL"
    }

    s8b_panorama {
        bigint id PK "NOT NULL"
        bigint scene_id FK "NOT NULL, UNIQUE"
        bigint s5_media_id "NOT NULL, media in S5 (no FK)"
        boolean is_partial "NOT NULL, incomplete 360 flag"
        double_precision yaw_min "NOT NULL"
        double_precision yaw_max "NOT NULL"
        double_precision pitch_min "NOT NULL"
        double_precision pitch_max "NOT NULL"
        double_precision initial_yaw "NOT NULL"
        double_precision initial_pitch "NOT NULL"
        varchar processing_status "NOT NULL: pending | processing | ready | failed"
        text error_message "NULL"
        timestamptz created_at "NOT NULL"
        timestamptz processed_at "NULL"
    }

    s8b_panorama_tile {
        bigint id PK "NOT NULL"
        bigint panorama_id FK "NOT NULL"
        smallint zoom_level "NOT NULL"
        varchar cube_face "NULL: front | back | left | right | up | down"
        integer tile_x "NOT NULL"
        integer tile_y "NOT NULL"
        text tile_path "NOT NULL, S8B object storage path"
        boolean is_base_level "NOT NULL, used for R&D preload strategy"
        timestamptz created_at "NOT NULL"
    }

    s8b_tour_link {
        bigint id PK "NOT NULL"
        bigint from_scene_id FK "NOT NULL"
        bigint to_scene_id FK "NOT NULL"
        double_precision yaw "NOT NULL"
        double_precision pitch "NOT NULL"
        double_precision target_yaw "NULL"
        double_precision target_pitch "NULL"
        varchar label "NULL"
        timestamptz created_at "NOT NULL"
    }

    s8b_tour_annotation {
        bigint id PK "NOT NULL"
        bigint scene_id FK "NOT NULL"
        bigint scene_reference_id FK "NULL, links hotspot to S7 item"
        double_precision yaw "NOT NULL"
        double_precision pitch "NOT NULL"
        varchar title "NOT NULL"
        text description "NULL"
        timestamptz created_at "NOT NULL"
    }

    s8b_memory {
        bigint id PK "NOT NULL"
        bigint story_id FK "NOT NULL"
        bigint scene_id FK "NULL, set if attached to specific scene"
        bigint author_user_id "NOT NULL, user in core (no FK)"
        varchar memory_type "NOT NULL: text | audio | text_and_audio"
        text text_content "NULL"
        bigint s5_audio_media_id "NULL, validated audio in S5 (no FK)"
        timestamptz created_at "NOT NULL"
    }

    s8b_scene_reference {
        bigint id PK "NOT NULL"
        bigint scene_id FK "NOT NULL"
        varchar provider_code "NOT NULL: C1 | C2 | S1 | S4 | S6 | S7"
        varchar resource_type "NOT NULL"
        bigint external_id "NOT NULL, ID in provider service (no FK)"
        varchar usage_role "NOT NULL: primary_subject | active_layer | then_and_now | route | annotation"
        timestamptz created_at "NOT NULL"
    }

    s8b_reference_snapshot {
        bigint id PK "NOT NULL"
        bigint scene_reference_id FK "NOT NULL, UNIQUE"
        varchar snapshot_title "NOT NULL"
        text snapshot_summary "NULL"
        jsonb snapshot_payload "NOT NULL, frozen reference payload"
        timestamptz captured_at "NOT NULL"
    }

    s8b_processed_event {
        bigint id PK "NOT NULL"
        varchar event_id UK "NOT NULL, idempotency key"
        varchar provider_code "NOT NULL: S1 | S4 | S6 | S7"
        varchar event_type "NOT NULL: updated | deleted | hidden"
        varchar resource_type "NOT NULL"
        bigint external_id "NOT NULL"
        timestamptz received_at "NOT NULL"
    }

    s8b_change_notification {
        bigint id PK "NOT NULL"
        bigint recipient_user_id "NOT NULL, story author in core (no FK)"
        bigint story_id FK "NOT NULL"
        bigint scene_reference_id FK "NOT NULL"
        bigint processed_event_id FK "NOT NULL"
        varchar change_type "NOT NULL: updated | deleted | hidden"
        text message "NOT NULL"
        boolean is_read "NOT NULL"
        timestamptz created_at "NOT NULL"
    }

    s8b_story ||--o{ s8b_story : "parent_story_id"
    s8b_story ||--o{ s8b_scene : "contains"
    s8b_scene ||--o| s8b_panorama : "has panorama"
    s8b_panorama ||--o{ s8b_panorama_tile : "sliced into"
    s8b_scene ||--o{ s8b_tour_link : "links from"
    s8b_scene ||--o{ s8b_tour_link : "links to"
    s8b_scene ||--o{ s8b_tour_annotation : "has annotation"
    s8b_scene_reference ||--o{ s8b_tour_annotation : "referenced by annotation"
    s8b_story ||--o{ s8b_memory : "has memory"
    s8b_scene ||--o{ s8b_memory : "attached to scene"
    s8b_scene ||--o{ s8b_scene_reference : "references external"
    s8b_scene_reference ||--o| s8b_reference_snapshot : "frozen snapshot"
    s8b_story ||--o{ s8b_change_notification : "alerts author"
    s8b_scene_reference ||--o{ s8b_change_notification : "affected reference"
    s8b_processed_event ||--o{ s8b_change_notification : "generates"
```

---

## ۳. توضیح جدول‌ها

<!-- این بخش در تسک S8-4 (توضیح کامل هر جدول با ستون‌های «ستون، نوع، قید، توضیح» و ۲ تا ۳ ردیف داده نمونه) تکمیل می‌شود. -->

---

## ۴. قرارداد و داده

<!-- این بخش در تسک S8-5 پس از نوشتن قرارداد OpenAPI در contracts/s8b/openapi.yaml تکمیل می‌شود. -->
