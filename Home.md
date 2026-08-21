# Luxe Home Estate — Layihə Wiki-si

> **Sənədin statusu:** kod bazasının tam texniki auditi əsasında hazırlanıb
> **Audit tarixi:** 21 avqust 2026
> **Audit edilən branch:** [`feat/cloudflare-workers-d1-deployment`](https://github.com/MuradoffTehmez/LuxeHome/tree/feat/cloudflare-workers-d1-deployment)
> **Audit edilən commit:** [`961491d`](https://github.com/MuradoffTehmez/LuxeHome/commit/961491d83dd767b03966fe0337ffaa6c4b9dea2a)
> **Production sayt:** [luxehomeestate.az](https://luxehomeestate.az)

Luxe Home Estate — Bakı bazarı üçün Azərbaycan dilli daşınmaz əmlak platformasıdır. Layihə əmlak elanları, yaşayış layihələri, xidmətlər, bloq, favoritlər və müraciət toplama funksiyalarını birləşdirir. Tətbiq Next.js App Router üzərində qurulub və Cloudflare Workers, D1, R2 və Cloudflare Images infrastrukturu üçün hazırlanıb.

Bu Wiki layihənin real kod vəziyyətini təsvir edir. Planlaşdırılmış, lakin hələ tam inteqrasiya edilməmiş imkanlar ayrıca qeyd olunur.

---

## Mündəricat

- [İcraçı xülasə](#icraçı-xülasə)
- [Məhsulun əhatə dairəsi](#məhsulun-əhatə-dairəsi)
- [Texnologiya steki](#texnologiya-steki)
- [Sistem arxitekturası](#sistem-arxitekturası)
- [Repozitoriya quruluşu](#repozitoriya-quruluşu)
- [Marşrutlar və istifadəçi axınları](#marşrutlar-və-istifadəçi-axınları)
- [Məlumat axını və sorğu təhlükəsizliyi](#məlumat-axını-və-sorğu-təhlükəsizliyi)
- [Məlumat bazası modeli](#məlumat-bazası-modeli)
- [Əmlak axtarışı və filtr müqaviləsi](#əmlak-axtarışı-və-filtr-müqaviləsi)
- [Autentifikasiya və admin panel](#autentifikasiya-və-admin-panel)
- [Cloudflare infrastrukturu](#cloudflare-infrastrukturu)
- [SEO və strukturlaşdırılmış data](#seo-və-strukturlaşdırılmış-data)
- [Dizayn sistemi və əlçatanlıq](#dizayn-sistemi-və-əlçatanlıq)
- [Lokal quraşdırma](#lokal-quraşdırma)
- [Mühit dəyişənləri](#mühit-dəyişənləri)
- [Əsas əmrlər](#əsas-əmrlər)
- [Deploy və əməliyyat qaydaları](#deploy-və-əməliyyat-qaydaları)
- [Keyfiyyət yoxlamaları](#keyfiyyət-yoxlamaları)
- [Risklər və texniki borc](#risklər-və-texniki-borc)
- [Tövsiyə olunan yol xəritəsi](#tövsiyə-olunan-yol-xəritəsi)
- [Kod konvensiyaları](#kod-konvensiyaları)

---

## İcraçı xülasə

Layihənin ictimai hissəsi işlək və kifayət qədər yetkindir: əsas səhifələr, elan kataloqu, detal səhifələri, layihələr, xidmətlər, bloq, əlaqə forması, favoritlər, SEO və mobil uyğun dizayn mövcuddur. Cloudflare üçün production və staging mühitləri ayrılıb, D1 bağlantısı Prisma adapteri ilə qurulub.

Əsas məhdudiyyət admin sistemidir. Güclü autentifikasiya nüvəsi və testləri yazılıb, lakin giriş forması, middleware və admin marşrutları ilə tam bağlanmayıb. Buna görə production mühitində admin funksiyası aktiv edilməməlidir.

### Hazırlıq matrisi

| Sahə | Vəziyyət | Qısa qiymətləndirmə |
|---|---:|---|
| İctimai sayt | ✅ Hazır | Əsas səhifələr və data axınları işləyir |
| Əmlak kataloqu | ✅ Hazır | URL əsaslı filter, sıralama və səhifələmə var |
| Əlaqə və lead toplama | 🟡 Qismən hazır | D1 yazısı və e-poçt var; anti-spam və rate limit inteqrasiyası çatmır |
| SEO | ✅ Hazır | Metadata, canonical, Open Graph, JSON-LD, sitemap və robots var |
| Cloudflare deploy | ✅ Hazır | Workers/OpenNext, D1 və R2 binding-ləri mövcuddur |
| Autentifikasiya nüvəsi | ✅ Hazır | PBKDF2, TOTP, sessiya, backup code, lockout və testlər var |
| Autentifikasiya inteqrasiyası | 🔴 Hazır deyil | Giriş forması və qorunan route axını faktiki sessiyaya bağlı deyil |
| Admin panel | 🔴 Demo | Dashboard və elan siyahısı mock data göstərir; CRUD yoxdur |
| Media idarəetməsi | 🟡 İnfrastruktur hazır | R2 binding var, upload endpoint və admin UI yoxdur |
| Avtomatlaşdırılmış testlər | 🟡 Məhdud | Auth üçün 40 unit test; integration/E2E və CI yoxdur |

### Kod bazasının ölçüsü

| Metrika | Nəticə |
|---|---:|
| Mənbə və konfiqurasiya faylları | 103 |
| Ümumi sətir sayı | 15 356 |
| `src/` faylları | 94 |
| `src/` sətir sayı | 12 697 |
| Prisma modeli | 19 |
| `page.tsx` marşrutu | 18 |
| Komponent | 33 |
| Test faylı | 6 |
| Unit test | 40 |

---

## Məhsulun əhatə dairəsi

Platforma aşağıdakı əsas imkanları təqdim edir:

- satış və kirayə elanlarının kataloqu;
- əmlak növü, şəhər, rayon, qiymət, otaq, sahə, təmir və sənəd üzrə filtrləmə;
- əmlak, layihə, xidmət və bloq detal səhifələri;
- lokal saxlanılan favoritlər və serverdən yenilənən favorit kartları;
- müraciətlərin D1 bazasına yazılması və Resend vasitəsilə bildiriş göndərilməsi;
- Azərbaycan dilində URL-lər və istifadəçi interfeysi;
- işıqlı və tünd tema;
- axtarış sistemləri üçün metadata, JSON-LD, sitemap və robots;
- Cloudflare edge infrastrukturunda production və staging deploy-u.

Şirkət, əlaqə, hüquqi sahiblik və naviqasiya məlumatlarının mərkəzi mənbəyi `src/config/site.ts` faylıdır. Brend və marka hüquqları **Əmiyev Bahadur Qafar oğluna** məxsusdur; bu məlumat footer və strukturlaşdırılmış datada qorunmalıdır.

---

## Texnologiya steki

| Qat | Texnologiya | Rol |
|---|---|---|
| Framework | Next.js 15.5.23 | App Router, Server Components, Server Actions, metadata |
| UI | React 19.1 | Komponent modeli və client interaksiyaları |
| Dil | TypeScript, strict mode | Statik tip təhlükəsizliyi |
| Stil | Tailwind CSS v4 | Token əsaslı responsive dizayn |
| ORM | Prisma 6.19.3 | Tipli sorğular və sxem idarəetməsi |
| Database | Cloudflare D1 / SQLite | Production və staging məlumat bazası |
| D1 adapter | `@prisma/adapter-d1` | Prisma ilə Workers D1 arasında əlaqə |
| Runtime | Cloudflare Workers + OpenNext | Edge deploy və Next.js adapteri |
| Media | Cloudflare R2 və Images | Media/cache binding-ləri və optimallaşdırma |
| E-poçt | Resend | Lead bildirişləri |
| Tema | `next-themes` | `.dark` klassı ilə tema idarəetməsi |
| Test | Vitest | Autentifikasiya nüvəsinin unit testləri |
| Kod keyfiyyəti | ESLint + TypeScript | Lint və typecheck keyfiyyət qapısı |

---

## Sistem arxitekturası

```mermaid
flowchart LR
    U[İstifadəçi / Brauzer] --> W[Cloudflare Worker]
    W --> N[Next.js App Router]
    N --> SC[Server Components]
    N --> SA[Server Actions]
    SC --> Q[src/lib/queries.ts]
    SA --> P[Prisma Client]
    Q --> P
    P --> A[@prisma/adapter-d1]
    A --> D1[(Cloudflare D1)]
    SA --> R[Resend]
    N --> R2[(Cloudflare R2)]
    N --> CI[Cloudflare Images]
    W --> RL[Rate Limit bindings]
```

### Əsas arxitektura prinsipləri

1. **Server-first yanaşma.** Səhifələrin böyük hissəsi Server Component-dir və məlumatı birbaşa `src/lib/queries.ts` üzərindən oxuyur.
2. **Ayrıca REST API qatı yoxdur.** Oxuma əməliyyatları server komponentlərində, yazma əməliyyatları Server Action-larda aparılır.
3. **Mərkəzləşdirilmiş public data qaydası.** İctimai əmlak sorğuları `publicPropertyWhere()` bazasından başlamalıdır.
4. **Tipli kart data müqaviləsi.** `propertyCardSelect`, `projectCardSelect` və `postCardSelect` UI komponentlərinin dəqiq data sahələrini müəyyən edir.
5. **Lazy D1 bağlantısı.** Prisma client Workers binding-i hazır olduqda `Proxy` vasitəsilə yaradılır; tətbiq kodunda ayrıca `new PrismaClient()` istifadə olunmur.
6. **URL state.** Əmlak filtrlərinin yeganə həqiqət mənbəyi Azərbaycan dilli query parametrləridir.

### Sorğunun tipik həyat dövrü

```mermaid
sequenceDiagram
    participant B as Brauzer
    participant P as Next.js səhifəsi
    participant Q as queries.ts
    participant DB as Cloudflare D1

    B->>P: GET /emlaklar?elan=SALE&seher=baki
    P->>P: Query parametrlərini doğrula və map et
    P->>Q: getProperties(filters)
    Q->>Q: publicPropertyWhere() + filterlər
    Q->>DB: Prisma/D1 sorğusu
    DB-->>Q: Elanlar + say
    Q-->>P: Tipli kart datası
    P-->>B: Server-render edilmiş HTML
```

---

## Repozitoriya quruluşu

```text
luxehome/
├─ prisma/
│  ├─ migrations/           # D1/SQLite sxem miqrasiyaları
│  ├─ schema.prisma         # 19 modeldən ibarət domen sxemi
│  ├─ seed.ts               # Lokal demo seed
│  └─ seed.sql              # Remote D1 üçün SQL seed
├─ public/                  # Statik asset-lər
├─ research/                # Bazar, hüquq və UX araşdırmaları
├─ specs/                   # Funksional və təhlükəsizlik spesifikasiyaları
├─ src/
│  ├─ app/
│  │  ├─ (site)/            # Navbar + Footer olan ictimai route qrupu
│  │  ├─ admin/             # Hazırda demo/admin skeleti
│  │  ├─ giris/             # Giriş səhifəsi
│  │  ├─ api/               # Məhdud texniki endpoint-lər
│  │  ├─ globals.css        # Tailwind v4 tokenləri və tema
│  │  ├─ layout.tsx         # Root metadata və provayderlər
│  │  ├─ robots.ts          # Robots qaydaları
│  │  └─ sitemap.ts         # Dinamik sitemap
│  ├─ components/
│  │  ├─ admin/             # Admin UI komponentləri
│  │  ├─ auth/              # Login UI
│  │  ├─ home/              # Ana səhifə blokları
│  │  ├─ layout/            # Navbar, Footer, Container, Section
│  │  ├─ property/          # Əmlak kartları, axtarış və filterlər
│  │  └─ ui/                # Ümumi UI primitivləri
│  ├─ config/site.ts        # Şirkət və naviqasiya məlumatları
│  └─ lib/
│     ├─ auth/              # Kriptoqrafiya, sessiya, TOTP və guard-lar
│     ├─ constants.ts       # Domen enum-ları, label və tone-lar
│     ├─ prisma.ts          # D1 adapterli singleton client
│     ├─ queries.ts         # Mərkəzi oxuma sorğuları
│     └─ seo.ts             # Metadata və JSON-LD generatorları
├─ middleware.ts            # Hazırda yalnız admin feature flag nəzarəti
├─ next.config.ts           # Next.js və image remote pattern-ləri
├─ open-next.config.ts      # OpenNext/Cloudflare konfiqurasiyası
├─ wrangler.jsonc           # Production və staging binding-ləri
└─ package.json             # Script-lər və dependency-lər
```

---

## Marşrutlar və istifadəçi axınları

### İctimai marşrutlar

| Marşrut | Təyinat | Render |
|---|---|---|
| `/` | Ana səhifə, seçilmiş elanlar və əsas bloklar | Dynamic |
| `/emlaklar` | Elan kataloqu, filter və səhifələmə | Dynamic |
| `/emlaklar/[slug]` | Əmlak detalı və əlaqə CTA-sı | Dynamic |
| `/layiheler` | Layihələr siyahısı | Dynamic |
| `/layiheler/[slug]` | Layihə detalı | Dynamic |
| `/xidmetler` | Xidmətlər siyahısı | Dynamic |
| `/xidmetler/[slug]` | Xidmət detalı | Dynamic |
| `/blog` | Bloq siyahısı və səhifələmə | Dynamic |
| `/blog/[slug]` | Bloq məqaləsi | Dynamic |
| `/favoritler` | Lokal favoritlərin server datası ilə göstərilməsi | Static shell + action |
| `/elaqe` | Əlaqə forması və şirkət məlumatları | Static |
| `/haqqimizda` | Şirkət haqqında səhifə | Static |
| `/giris` | Admin giriş UI-sı; hazırda real auth-a bağlı deyil | Static |
| `/mexfilik-siyaseti` | Məxfilik siyasəti | Static |
| `/istifade-sertleri` | İstifadə şərtləri | Static |
| `/kuki-siyaseti` | Kuki siyasəti | Static |
| `/sitemap.xml` | Dinamik sitemap | Dynamic |
| `/robots.txt` | Crawl qaydaları | Static |

### Admin marşrutları

| Marşrut | Mövcud vəziyyət |
|---|---|
| `/admin` | Mock statistikalar göstərən dashboard |
| `/admin/emlaklar` | Mock elan cədvəli; real CRUD yoxdur |
| Digər admin naviqasiya linkləri | Hələ yaradılmayıb və 404 qaytarır |

### Favorit axını

Favorit ID-ləri brauzerin `localStorage` yaddaşında saxlanılır. Favoritlər səhifəsi həmin ID-ləri Server Action-a göndərir; server yalnız public status qaydalarına uyğun elanları qaytarır. Bu yanaşma hesab yaratmadan favorit funksiyası verir, lakin cihazlararası sinxronizasiya etmir.

### Lead axını

Əlaqə forması serverdə doğrulanır, `Lead` modelinə yazılır və Resend konfiqurasiya olunubsa bildiriş e-poçtu göndərilir. Hazırkı ümumi form bütün mənbələri faktiki olaraq `CONTACT` kimi qeyd edir; əmlak, layihə və xidmət kontekstinin ayrıca saxlanması gələcək işdir.

---

## Məlumat axını və sorğu təhlükəsizliyi

### Public əmlak qaydası

Hər yeni ictimai əmlak sorğusu aşağıdakı iki şərti daşıyan `publicPropertyWhere()` bazasından başlamalıdır:

- `deletedAt: null` — soft-delete edilmiş elanlar gizlənir;
- status `PUBLIC_PROPERTY_STATUSES` siyahısında olmalıdır — qaralama və daxili elanlar sızmır.

Bu qaydanın təkrarlanması əvəzinə mərkəzi helper-dan istifadə təhlükəsizlik sərhədidir.

### Kart select-ləri

Kart komponentləri yalnız ehtiyac duyduğu sahələri alır:

- `propertyCardSelect` → `PropertyCardData`;
- `projectCardSelect` → `ProjectCardData`;
- `postCardSelect` → `PostCardData`.

Select dəyişdikdə komponent tipi Prisma-dan avtomatik yenilənir. Bu, UI ilə sorğu qatının uyğunsuzluğunu compile mərhələsində aşkarlayır.

### Database portativliyi

Development və production D1/SQLite istiqamətindədir. Bununla belə, yeni sorğular SQLite-a xas davranışa bağlanmamalıdır. Xüsusilə mətn `contains` davranışı gələcək PostgreSQL keçidində case sensitivity fərqi yarada bilər.

---

## Məlumat bazası modeli

Sxem 19 modeldən ibarətdir və beş əsas domenə bölünür.

### 1. İstifadəçi və təhlükəsizlik

- `User` — rol, icazə, parol hash-i, 2FA vəziyyəti və hesab kilidi;
- `Session` — hash-lənmiş session token, sliding/absolute expiry və revoke;
- `BackupCode` — birdəfəlik 2FA bərpa kodları;
- `LoginAttempt` — uğurlu/uğursuz giriş auditi və IP məlumatı.

### 2. Əmlak domeni

- `PropertyType` — əmlak taksonomiyası;
- `Location` — şəhər, rayon, metro, qəsəbə və landmark iyerarxiyası;
- `Feature` — xüsusiyyət kataloqu;
- `PropertyFeature` — elan-xüsusiyyət many-to-many əlaqəsi;
- `Property` — əsas elan və kommersiya məlumatları;
- `PropertyImage` — sıralanan elan şəkilləri.

### 3. Kontent

- `Project` və `ProjectImage` — yaşayış layihələri;
- `Service` — şirkət xidmətləri;
- `BlogCategory` və `BlogPost` — bloq taksonomiyası və məqalələr.

### 4. CRM və istifadəçi fəaliyyəti

- `Lead` — müraciət, mənbə, status və əlaqəli obyektlər;
- `Favorite` — gələcək hesab əsaslı favorit modeli.

### 5. Sistem

- `Media` — media obyektlərinin metadata-sı;
- `Setting` — açar-dəyər tipli sistem ayarları.

### Sadələşdirilmiş əlaqə diaqramı

```mermaid
erDiagram
    USER ||--o{ SESSION : has
    USER ||--o{ BACKUP_CODE : owns
    USER ||--o{ LOGIN_ATTEMPT : records

    PROPERTY_TYPE ||--o{ PROPERTY : classifies
    LOCATION ||--o{ LOCATION : contains
    LOCATION ||--o{ PROPERTY : locates
    PROPERTY ||--o{ PROPERTY_IMAGE : has
    PROPERTY ||--o{ PROPERTY_FEATURE : has
    FEATURE ||--o{ PROPERTY_FEATURE : describes
    PROPERTY ||--o{ LEAD : receives

    PROJECT ||--o{ PROJECT_IMAGE : has
    PROJECT ||--o{ LEAD : receives
    SERVICE ||--o{ LEAD : receives

    BLOG_CATEGORY ||--o{ BLOG_POST : groups
```

### Domen dəyərləri

D1/SQLite native enum vermədiyi üçün status, rol, kateqoriya və oxşar dəyərlər `String` kimi saxlanılır. Qəbul edilən dəyərlərin yeganə mənbəyi `src/lib/constants.ts` olmalıdır:

- `PROPERTY_STATUSES`, `LISTING_TYPES`, `RENOVATIONS`;
- `DOCUMENT_STATUSES`, `PRICE_PERIODS`;
- `PROJECT_STATUSES`, `POST_STATUSES`, `LEAD_STATUSES`;
- `ROLES`, `PERMISSIONS`, `ROLE_PERMISSIONS`.

UI label-ləri və badge rəngləri də eyni fayldakı `*_LABELS` və `*_TONE` xəritələrindən alınmalıdır. Status mətnlərini hardcode etmək olmaz.

---

## Əmlak axtarışı və filtr müqaviləsi

URL query parametrləri filter vəziyyətinin yeganə həqiqət mənbəyidir. `SearchPanel` tərəfindən göndərilən adlar ilə `/emlaklar` səhifəsinin oxuduğu adlar tam uyğun qalmalıdır.

| Query parametri | Domen sahəsi | Nümunə |
|---|---|---|
| `elan` | listing type | `SALE`, `RENT` |
| `axtaris` | mətn axtarışı | `Nərimanov` |
| `tip` | əmlak növü | slug |
| `seher` | şəhər | location slug |
| `rayon` | rayon | location slug |
| `otaq` | otaq sayı | `3` |
| `min`, `max` | qiymət intervalı | `100000`, `250000` |
| `sahe_min`, `sahe_max` | sahə intervalı | `80`, `150` |
| `temir` | təmir statusu | domen sabiti |
| `sened` | sənəd statusu | domen sabiti |
| `siralama` | sıralama | tətbiq müqaviləsi |
| `sehife` | səhifə | müsbət tam ədəd |

`elan` üçün istifadəçiyə görünən Azərbaycan dilində label yox, `LISTING_TYPES` dəyəri göndərilir. `SearchPanel` ilkin vəziyyəti server komponentindən `initial` propu ilə alır; bu, ana səhifənin statik render imkanını qoruyur.

Hazırda query qatı bəzi əlavə filtrləri dəstəkləsə də bütün filterlər URL/UI ilə tam bağlanmayıb. Xüsusiyyət, bina tipi, ipoteka və hissəli ödəniş növbəti iterasiyada tamamlanmalıdır.

---

## Autentifikasiya və admin panel

### Hazır olan təhlükəsizlik nüvəsi

Kod bazasında aşağıdakı imkanlar mövcuddur və unit testlərlə yoxlanılıb:

- Web Crypto əsaslı PBKDF2-SHA-256 parol hash-ləmə;
- 210 000 iterasiya və random salt;
- TOTP secret-lərinin AES-GCM ilə şifrələnməsi;
- HKDF ilə məqsəd-spesifik açar törətmə;
- TOTP doğrulamasında ±1 zaman addımı;
- SHA-256 hash-lənmiş birdəfəlik backup code-lar;
- hash-lənmiş session token-ləri;
- 8 saat sliding və 7 gün absolute session müddəti;
- sessiyanın revoke və expiry nəzarəti;
- rol/icazə matrisi və server-side guard-lar;
- giriş rate limit-i, progressive lockout və audit cəhdləri.

### Hələ tamamlanmayan inteqrasiya

Bu nüvə hazır olsa da production auth axını hələ bitməyib:

- commit-dəki giriş forması real credential action əvəzinə `/admin` route-na yönləndirir;
- `middleware.ts` session cookie-ni yoxlamır, yalnız `ADMIN_ENABLED` feature flag-ına baxır;
- `admin/layout.tsx` `requireUser()` və ya ekvivalent server guard istifadə etmir;
- `/giris/dogrulama`, `/giris/2fa-qurulumu` və `/admin/hesabim` marşrutları yoxdur;
- admin dashboard və elan cədvəli mock data istifadə edir;
- CRUD, media upload, audit UI və istifadəçi idarəetməsi yoxdur;
- `auth:create-admin` scripti qeyd edilsə də uyğun `prisma/create-admin.ts` faylı commit-də yoxdur.

> [!CAUTION]
> `ADMIN_ENABLED=true` yalnız giriş forması, middleware və bütün admin layout-ları real session guard-a bağlandıqdan sonra production-da aktiv edilməlidir. Hazırkı staging konfiqurasiyasında admin feature flag açıqdır və demo admin route-ları auth ilə qorunmur.

### Auth tamamlama üçün qəbul meyarları

1. Login Server Action real istifadəçi, parol, lockout və rate limit yoxlaması aparır.
2. TOTP aktiv istifadəçi verification route-na yönləndirilir.
3. Session cookie `HttpOnly`, `Secure`, `SameSite=Lax/Strict` və məhdud path ilə yazılır.
4. Middleware və admin server layout-u müdafiəni təkrarlayır.
5. Hər admin mutation ayrıca permission yoxlayır.
6. Logout və “bütün sessiyalardan çıxış” revoke əməliyyatı aparır.
7. Integration və E2E testlər giriş, 2FA, lockout, session expiry və icazələri yoxlayır.

---

## Cloudflare infrastrukturu

### Production və staging izolyasiyası

| Resurs | Production | Staging |
|---|---|---|
| Worker | `luxehomeestate` | `luxehomeestate-staging` |
| D1 | `luxehome-db` | ayrıca staging D1 |
| Media R2 | `luxehome-media` | ayrıca staging R2 |
| Next cache R2 | `luxehome-next-cache` | ayrıca staging cache |
| Domain | production domenləri | staging worker URL/domain |
| `IS_STAGING` | `false` | `true` |
| `ADMIN_ENABLED` | `false` saxlanmalıdır | hazırda `true` |
| Rate limit namespace | production | ayrıca staging namespace |

### Binding-lər

- `DB` — Cloudflare D1 məlumat bazası;
- `MEDIA` — media üçün R2 bucket;
- Next/OpenNext cache binding-i — framework cache;
- auth və contact üçün ayrı rate limit binding-ləri;
- Cloudflare Images hesab identifikatoru və delivery məlumatları.

### OpenNext

Next.js tətbiqi `@opennextjs/cloudflare` vasitəsilə Worker formatına çevrilir. `next.config.ts` daxilindəki `outputFileTracingRoot: import.meta.dirname` monorepo/üst qovluq lockfile aşkarlanması problemini önləmək üçün qəsdən saxlanılıb.

### Media vəziyyəti

R2 infrastrukturu və model mövcuddur, lakin upload endpoint, permission yoxlaması, image processing axını və admin media kitabxanası hələ tətbiq edilməyib.

---

## SEO və strukturlaşdırılmış data

`src/lib/seo.ts` SEO qaydalarının mərkəzi qatıdır:

- `buildMetadata()` — title, description, canonical, Open Graph və Twitter metadata;
- `siteUrl()` — mütləq URL qurucusu;
- `organizationSchema()` — `RealEstateAgent` təşkilat sxemi;
- `propertySchema()` — daşınmaz əmlak sxemi;
- `articleSchema()` — bloq məqaləsi sxemi;
- `serviceSchema()` — xidmət sxemi;
- `breadcrumbSchema()` — breadcrumb struktur datası.

`app/sitemap.ts` public elan, layihə, xidmət və məqalələrdən dinamik sitemap yaradır. `robots.ts` crawl qaydalarını verir və admin route-larını bloklayır.

### SEO üzrə açıq məqamlar

- staging mühitində bütün route-ların ardıcıl `noindex` olması ayrıca yoxlanmalıdır;
- ana səhifənin root metadata-sı staging canonical/noindex strategiyası ilə eyniləşdirilməlidir;
- blog JSON-LD daxilində göstərilən `/logo.png` asset-i faktiki asset ilə uyğunlaşdırılmalıdır;
- client share linkləri public base URL-i browser-safe mənbədən almalıdır;
- layihə detalında status və URL-lər mərkəzi sabit/helper-lardan gəlməlidir.

---

## Dizayn sistemi və əlçatanlıq

### Token əsaslı tema

`src/app/globals.css` Tailwind v4 `@theme` blokunda brend tokenlərini saxlayır:

- `ivory`, `navy`, `gold` brend rəngləri;
- `ink`, `ink-soft`, `ink-muted` mətn tokenləri;
- `line`, `line-strong` sərhəd tokenləri;
- `success`, `warning`, `danger`, `info` semantik rənglər.

Dark mode komponentlərdə `dark:` prefiksləri ilə deyil, `.dark` klassı altında CSS dəyişənlərinin yenidən təyin edilməsi ilə işləyir. Yeni komponentlər `bg-ivory`, `text-ink`, `border-line` kimi semantik tokenlərdən istifadə etməlidir.

### Layout primitivləri

- `Container` — maksimum en və horizontal padding;
- `Section` — standart şaquli ritm.

`Section` boşluğu `spacing="default | cozy | compact | none"` propu ilə idarə edilməlidir. Tam custom boşluq lazımdırsa əvvəlcə `spacing="none"` verilməlidir.

### Əlçatanlıq bazası

Kod bazasında fokus stilləri, rəng kontrastı üçün ayrıca dark tokenlər, responsive naviqasiya və `prefers-reduced-motion` nəzərə alınır. Yeni UI aşağıdakı tələbləri qorumalıdır:

- semantik HTML;
- klaviatura ilə tam istifadə;
- görünən focus state;
- form label və xəta əlaqəsi;
- mənalı alt mətn;
- hər iki temada WCAG uyğun kontrast;
- animasiyanın reduced-motion rejimində zəiflədilməsi.

---

## Lokal quraşdırma

### Tələblər

- Node.js 20+;
- npm;
- Cloudflare/Wrangler hesabı yalnız remote D1 və deploy üçün;
- lokal development üçün `.env` faylı.

### Addımlar

```bash
git clone https://github.com/MuradoffTehmez/LuxeHome.git
cd LuxeHome
npm install
cp .env.example .env
npx prisma generate
npm run db:push
npm run db:seed
npm run dev
```

Tətbiq standart olaraq `http://localhost:3000` ünvanında açılır.

### Lokal database

Prisma schema D1/SQLite uyğunluğunda saxlanılır. Development üçün `DATABASE_URL` lokal SQLite faylına yönləndirilə bilər. Tətbiq runtime-da Cloudflare `DB` binding-i mövcud olduqda D1 adapterindən istifadə edir.

---

## Mühit dəyişənləri

| Dəyişən | Təyinat | Məxfilik |
|---|---|---|
| `DATABASE_URL` | Lokal Prisma database bağlantısı | Daxili |
| `AUTH_SECRET` | Session/TOTP kriptoqrafiyası üçün əsas secret | **Secret** |
| `SITE_URL` | Server-side mütləq URL bazası | Public config |
| `NEXT_PUBLIC_SITE_URL` | Browser və metadata üçün public URL | Public |
| `SEED_ADMIN_EMAIL` | Seed zamanı admin e-poçtu | Daxili |
| `SEED_ADMIN_PASSWORD` | Seed zamanı ilkin admin parolu | **Secret** |
| `RESEND_API_KEY` | Resend API açarı | **Secret** |
| `RESEND_FROM_EMAIL` | Göndərən ünvan | Daxili |
| `NOTIFICATION_EMAIL` | Lead bildiriş ünvanı | Daxili |
| `ADMIN_ENABLED` | Admin route feature flag | Public config |
| `IS_STAGING` | Staging SEO və davranış flag-i | Public config |

Secret-lər Git-ə commit edilməməli, Cloudflare secret store və ya təhlükəsiz lokal `.env` daxilində saxlanmalıdır.

---

## Əsas əmrlər

| Əmr | Təyinat |
|---|---|
| `npm run dev` | Lokal development server |
| `npm run build` | Production build |
| `npm run typecheck` | `tsc --noEmit` |
| `npm run lint` | ESLint |
| `npm test` | Vitest suite |
| `npm run db:migrate` | Lokal Prisma migration |
| `npm run db:push` | Migration yaratmadan schema tətbiqi |
| `npm run db:seed` | Lokal taksonomiya və demo kontent |
| `npm run db:studio` | Prisma Studio |
| `npm run db:reset` | Lokal database reset + seed |
| `npm run cf:typegen` | Cloudflare binding type-lərini yenilə |
| `npm run preview` | OpenNext preview |
| `npm run deploy` | Production Worker deploy |
| `npm run deploy:staging` | Staging Worker deploy |

> [!WARNING]
> `db:seed:remote` mövcud D1 məlumatlarını silə və demo data ilə əvəz edə bilər. Remote seed yalnız təsdiqlənmiş backup, düzgün environment və explicit secret-lərlə işlədilməlidir.

`db:clean-demo` scripti qeyd edilib, lakin `prisma/clean-demo.ts` faylı mövcud deyil və əməliyyat xəta ilə dayanır.

---

## Deploy və əməliyyat qaydaları

### Tövsiyə olunan deploy ardıcıllığı

1. Hədəf environment-in production və ya staging olduğunu açıq təsdiqlə.
2. `git status` və deploy ediləcək commit SHA-nı yoxla.
3. `npm ci` ilə lockfile-a uyğun dependency qur.
4. `npm run typecheck` işlət.
5. `npm run lint` işlət.
6. `npm test` işlət.
7. `npm run build` işlət.
8. D1 migration-larını əvvəl staging-də tətbiq et.
9. Staging smoke test apar.
10. Production migration və deploy et.
11. Ana səhifə, katalog, detal, əlaqə, sitemap və robots üçün smoke test apar.
12. Cloudflare log və error rate-i izlə.

### Migration qaydası

- Migration faylı source control-da saxlanmalıdır.
- Production D1 dəyişikliklərindən əvvəl backup alınmalıdır.
- D1 multi-step transaction təminatlarının məhdudluğu nəzərə alınmalıdır.
- Geri dönmə planı olmayan destruktiv migration birbaşa production-da işlədilməməlidir.
- Seed migration əvəzi deyil.

### Secret rotasiyası

`AUTH_SECRET` dəyişdirildikdə mövcud sessiyalar və şifrələnmiş TOTP secret-ləri təsirlənə bilər. Rotasiya versiyalı açar strategiyası və keçid planı ilə aparılmalıdır. Resend və Cloudflare credential-ları sızma şübhəsində dərhal revoke edilməlidir.

### Production təhlükəsizlik qapısı

Production deploy üçün aşağıdakılar məcburidir:

- `ADMIN_ENABLED=false`, auth inteqrasiyası tamamlanana qədər;
- seed default parollarının istifadə edilməməsi;
- staging-in `noindex` qaydasının yoxlanması;
- D1 backup və migration planı;
- əlaqə forması üçün ən azı rate limit və bot müdafiəsi;
- Cloudflare secret-lərinin repo tarixçəsində olmaması.

---

## Keyfiyyət yoxlamaları

Audit edilən commit üzərində aşağıdakı yoxlamalar uğurla tamamlanıb:

| Yoxlama | Nəticə |
|---|---:|
| TypeScript `tsc --noEmit` | ✅ Keçdi |
| ESLint | ✅ Keçdi |
| Vitest | ✅ 6 fayl, 40/40 test keçdi |
| Next.js production build | ✅ Keçdi |
| Static generation | ✅ 16/16 səhifə |

Build Next.js 15.5.23 ilə uğurla tamamlanıb. Shared first-load JavaScript təxminən 102 kB, middleware ölçüsü təxminən 33.9 kB olub.

Hazırkı testlər əsasən saf autentifikasiya funksiyalarını əhatə edir. Database integration, Server Action, UI component və browser E2E testləri yoxdur.

---

## Risklər və texniki borc

### P0 — production təhlükəsizliyi

| Risk | Təsir | Tövsiyə |
|---|---|---|
| Admin route-ları real auth ilə qorunmur | İcazəsiz admin görünüşü və gələcək mutation riski | Production-da admin-i bağlı saxla; middleware + server guard + action permission tətbiq et |
| Staging admin flag açıqdır | Public staging URL-də demo admin görünə bilər | Auth tamamlanana qədər staging-də də söndür və ya Access ilə qoru |
| Remote seed silici əməliyyat aparır | Məlumat itkisi | Backup, explicit environment confirmation və təhlükəsiz seed proseduru əlavə et |
| Seed default credential/logging riski | Admin hesabının ələ keçirilməsi | Default parolu ləğv et, parolu heç vaxt loglama, bir dəfəlik bootstrap axını qur |

### P1 — təhlükəsizlik və məlumat bütövlüyü

| Risk | Təsir | Tövsiyə |
|---|---|---|
| Contact rate limit binding istifadə edilmir | Spam və resurs sui-istifadəsi | Rate limit + honeypot + Turnstile əlavə et |
| E-poçt HTML-də istifadəçi input-u escape edilmir | Bildiriş e-poçtunda markup injection | Bütün user-controlled dəyərləri HTML escape et |
| Bloq `dangerouslySetInnerHTML` istifadə edir | Gələcək XSS və Markdown render uyğunsuzluğu | Sanitized Markdown renderer tətbiq et |
| Auth multi-step yazıları atomik deyil | Qismən sessiya/2FA vəziyyəti | Idempotent kompensasiya və ardıcıllıq guard-ları qur |
| D1 backup/restore avtomatlaşdırılmayıb | Recovery müddəti uzanır | Planlı export, retention və restore drill əlavə et |

### P1 — funksional boşluqlar

| Boşluq | Mövcud davranış | Hədəf |
|---|---|---|
| Admin CRUD | Mock dashboard və cədvəl | Əmlak, layihə, bloq, lead və media idarəetməsi |
| Media upload | R2 binding var | Signed/guarded upload, optimallaşdırma və media kitabxanası |
| Lead konteksti | Bütün formalar ümumi `CONTACT` mənbəyidir | Əmlak/layihə/xidmət ID-si və source saxlanması |
| Filter UI | Query qatının bütün imkanları açıq deyil | Xüsusiyyət, bina tipi, ipoteka və hissəli ödəniş |
| Loading UI | Skeleton komponentlər var | Route səviyyəsində `loading.tsx` sərhədləri |

### P2 — keyfiyyət və məhsul yetkinliyi

| Mövzu | Problem | Tövsiyə |
|---|---|---|
| CI yoxdur | Keyfiyyət qapıları manualdır | GitHub Actions: typecheck, lint, test, build |
| Integration/E2E yoxdur | Real istifadəçi axınları qorunmur | D1 integration + Playwright E2E |
| Share URL | Client-də server env helper-i istifadə olunur | `NEXT_PUBLIC_SITE_URL` və ya serverdən hazır URL prop-u |
| Bloq səhifələmə | NaN/mənfi page input-u sərt normallaşdırılmır | Müsbət tam ədədə clamp et |
| Staging metadata | Root və page metadata qaydaları fərqlənə bilər | Vahid prod canonical + staging noindex strategiyası |
| Demo məlumatlar | Statistikalar təsdiqlənməyib | `isDemo` işarəsini saxla, real data ilə əvəz et |
| Hüquqi mətn | Texniki draft səviyyəsindədir | Hüquqşünas təsdiqi al |
| Demo şəkillər | Unsplash mənbəlidir | Lisenziyalı real media və alt mətn auditinə keç |

---

## Tövsiyə olunan yol xəritəsi

### Mərhələ 1 — təhlükəsiz admin girişi

- login Server Action-ı real auth nüvəsinə bağla;
- TOTP verification və enrollment route-larını tamamla;
- session cookie lifecycle və logout tətbiq et;
- middleware və admin server layout guard-larını aktiv et;
- hər mutation üçün permission yoxlaması əlavə et;
- integration və E2E auth testləri yaz;
- təhlükəsiz `create-admin` bootstrap proseduru qur.

### Mərhələ 2 — əməliyyat admin paneli

- əmlak CRUD və status workflow;
- şəkil sıralama, R2 upload və Cloudflare Images inteqrasiyası;
- layihə, xidmət və bloq redaktoru;
- lead pipeline və status idarəetməsi;
- audit log və aktiv sessiya idarəetməsi.

### Mərhələ 3 — ictimai saytın möhkəmləndirilməsi

- contact anti-spam və rate limit;
- bütün əmlak filterlərinin UI inteqrasiyası;
- sanitized Markdown bloq renderer-i;
- share/canonical/staging SEO düzəlişləri;
- route loading və error sərhədləri;
- real media və təsdiqlənmiş şirkət statistikaları.

### Mərhələ 4 — keyfiyyət və observability

- GitHub Actions CI;
- D1 integration test environment;
- kritik axınlar üçün browser E2E;
- structured logging və error tracking;
- backup/restore avtomatlaşdırması və drill;
- performans büdcəsi və Core Web Vitals monitorinqi.

---

## Kod konvensiyaları

### Dil

- dəyişən, funksiya, tip və fayl identifikatorları ingiliscə;
- şərhlər və istifadəçiyə görünən mətnlər azərbaycanca;
- route və query parametrləri layihənin mövcud Azərbaycan dili müqaviləsinə uyğun.

### Data və Prisma

- tətbiq daxilində yalnız `src/lib/prisma.ts` singleton-u istifadə edilir;
- `new PrismaClient()` yalnız `prisma/` altındakı standalone scriptlərdə qəbul edilir;
- public əmlak sorğuları `publicPropertyWhere()` ilə başlayır;
- status və domen string-ləri hardcode edilmir;
- select dəyişiklikləri əlaqəli kart komponentləri və tiplərlə birlikdə yoxlanır.

### UI

- rənglər semantik design token-lardan gəlir;
- komponentlərdə `dark:` prefiksi yazılmır;
- `Section` boşluğu `spacing` propu ilə idarə edilir;
- şirkət məlumatları `siteConfig` xaricində təkrarlanmır;
- yeni xarici image domain-i üçün `next.config.ts` remote pattern-i yenilənir.

### Dəyişiklikdən əvvəl completion checklist

- [ ] İstifadəçiyə görünən mətn Azərbaycan dilindədir
- [ ] Status və label mərkəzi constant-dan gəlir
- [ ] Public query təhlükəsizlik predicate-i saxlayır
- [ ] Dark/light tema yoxlanıb
- [ ] Klaviatura və focus davranışı yoxlanıb
- [ ] `npm run typecheck` keçib
- [ ] `npm run lint` keçib
- [ ] `npm test` keçib
- [ ] `npm run build` keçib
- [ ] Migration/deploy üçün rollback planı var

---

## Nəticə

Luxe Home Estate güclü ictimai frontend, mərkəzləşdirilmiş domen qaydaları və Cloudflare-native data/deploy bazası olan yaxşı strukturlaşdırılmış layihədir. Ən vacib növbəti addım mövcud autentifikasiya nüvəsini giriş UI-sı, middleware və bütün admin server əməliyyatları ilə tam bağlamaqdır. Bundan sonra admin CRUD, media pipeline, anti-spam, CI və E2E testlər layihəni təhlükəsiz production əməliyyat platformasına çevirəcək.

Bu Wiki yeni funksiyalar, migration-lar və təhlükəsizlik qərarları ilə birlikdə yenilənməlidir. Sənədləşdirilməmiş production davranışı texniki borc kimi qəbul edilməlidir.
