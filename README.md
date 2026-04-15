# productDocument
## proje nedir?

Bu proje, multi-tenant (çok kiracılı) bir SaaS e-ticaret platformudur. Tek bir uygulama olarak deploy edilir ama içeride birbirinden bağımsız iş modülleri barındırır. Her mağaza (tenant) aynı altyapıyı paylaşır; verileri Row-Level Security ile izole edilir.

Geleneksel monolitik e-ticaret çözümlerinden farkı:
- Modüler monolitik mimari -- her iş alanı (sipariş, ödeme, envanter, kargo vb.) bağımsız bir modül
- Çalışma zamanında modül yönetimi -- tenant bazında modüller açılıp kapatılabilir
- Türkiye'ye özel entegrasyonlar -- İyzico, Yurtiçi Kargo, e-Fatura, KVKK uyumu

### kime hitap ediyor?

- Kendi e-ticaret altyapısını kurmak isteyen SaaS girişimcileri
- Birden fazla mağazayı tek platformda yönetmek isteyen işletmeler
- Modüler mimari öğrenmek isteyen geliştiriciler

---

## mimari genel bakış

```
┌─────────────────────────────────────────────────────────────┐
│                        İSTEMCİLER                           │
│   Tarayıcı (SSR)  │  Mobil Uygulama  │  Dış Sistem (API)   │
└────────────────────┼────────────────────────────────────────┘
                     │ HTTPS
┌────────────────────▼────────────────────────────────────────┐
│                   API GATEWAY / NGINX                       │
│           Rate Limiting, SSL, Load Balancing                │
└────────────────────┼────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│              SPRING BOOT UYGULAMA SUNUCUSU                  │
│                                                             │
│  ┌─────────┐ ┌─────────┐ ┌─────────┐ ┌─────────┐          │
│  │  Ürün   │ │ Sipariş │ │  Ödeme  │ │ Envanter│          │
│  │ Modülü  │ │ Modülü  │ │ Modülü  │ │ Modülü  │          │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘          │
│       │            │           │            │               │
│  ┌────▼────┐ ┌────▼────┐ ┌────▼────┐ ┌────▼────┐          │
│  │  Kargo  │ │Kullanıcı│ │Kampanya │ │ Fatura  │          │
│  │ Modülü  │ │ Modülü  │ │ Modülü  │ │ Modülü  │          │
│  └────┬────┘ └────┬────┘ └────┬────┘ └────┬────┘          │
│       │            │           │            │               │
│  ┌────▼────┐ ┌────▼────┐ ┌────▼────┐ ┌────▼────┐          │
│  │Bildirim │ │  Yorum  │ │Analitik │ │ Kiracı  │          │
│  │ Modülü  │ │ Modülü  │ │ Modülü  │ │ Modülü  │          │
│  └─────────┘ └─────────┘ └─────────┘ └─────────┘          │
│                                                             │
│  ┌─────────────────────────────────────────────────────┐   │
│  │  Common Paketi: BaseEntity, DomainEvent, ApiResponse│   │
│  │  Event Bus (Spring Events → RabbitMQ)               │   │
│  │  TenantContext, Security Filter, GlobalExceptionHdlr│   │
│  └─────────────────────────────────────────────────────┘   │
└────┬──────────┬──────────┬──────────┬──────────────────────┘
     │          │          │          │
┌────▼───┐ ┌───▼───┐ ┌───▼───┐ ┌───▼───┐
│PostgreSQL│ │ Redis │ │ MinIO │ │Elastic│
│  16+   │ │  7+   │ │(S3)   │ │Search │
│ Ana DB │ │Cache  │ │Dosya  │ │Arama  │
│ + RLS  │ │Session│ │Depolam│ │Motoru │
└────────┘ └───────┘ └───────┘ └───────┘
```

### temel mimari kararlar

| karar | seçim | neden |
|-------|-------|-------|
| mimari stil | modüler monolitik | mikro servis karmaşıklığı olmadan modül izolasyonu |
| veritabanı | PostgreSQL 16 | JSONB, RLS (multi-tenant izolasyon), Türkçe full-text search |
| multi-tenant strateji | paylaşımlı DB + RLS | maliyet etkin, kolay migration, tek yedekleme |
| backend framework | Spring Boot 3.2+ (Java 21) | geniş ekosistem, virtual threads, güvenlik altyapısı |
| frontend rendering | Thymeleaf + Tailwind + Vite (SSR) | SEO dostu, düşük karmaşıklık |
| frontend interactivity | htmx + Alpine.js | htmx: tam sayfa yenileme yerine partial HTML swap (SSR uyumlu). Alpine.js: dropdown, modal, tab gibi hafif client-side etkileşimler (SPA framework gerektirmez) |
| frontend test | Playwright | multi-browser tek API, mobil emülasyon, SSR sayfalarıyla doğrudan uyum |
| arama motoru | Elasticsearch 8+ (fallback: pg_trgm) | fuzzy matching, Türkçe stemming, autocomplete, faceted search. PostgreSQL trigram similarity fallback olarak |
| modül iletişimi | Spring Events (sonrasında RabbitMQ) | başlangıçta basit, ölçekte geçiş kolay |
| entity yaklaşımı | pragmatik JPA | domain entity = JPA entity, gereksiz katman yok |

Detaylı gerekçeler: `docs/guides/developer/architecture-decisions.md`

---

## modül kataloğu

Platform 12 iş modülü ve 1 altyapı modülünden oluşur. İş modüllerinin 4'ü çekirdek (her zaman aktif), 8'i eklenti (tenant bazında açılıp kapatılabilir). Altyapı modülü tüm iş modüllerinin ürettiği aranabilir veriyi indeksler ve sorgulanabilir kılar.

### çekirdek modüller

| modül | paket | sorumluluk | temel entity |
|-------|-------|------------|-------------|
| kullanıcı | `module.user` | kayıt, giriş, profil, RBAC rol yönetimi | User |
| kiracı | `module.tenant` | multi-tenant yapılandırma, plan yönetimi, modül aktivasyonu | Tenant |
| ürün | `module.product` | ürün CRUD, varyant yönetimi, kategorilendirme, görsel yönetimi | Product, Category, ProductVariant, ProductImage |
| sipariş | `module.order` | sipariş oluşturma, durum yönetimi, snapshot deseni, iade | Order, OrderItem, OrderStatusHistory |

### eklenti modüller

| modül | paket | sorumluluk | temel entity |
|-------|-------|------------|-------------|
| ödeme | `module.payment` | İyzico/PayTR entegrasyonu, 3D Secure, iade | Payment, PaymentTransaction |
| envanter | `module.inventory` | stok takibi, rezervasyon, depo yönetimi | InventoryItem, StockMovement, Warehouse |
| kargo | `module.shipping` | kargo entegrasyonu (Yurtiçi, MNG, Aras), takip | Shipment, ShipmentEvent |
| kampanya | `module.campaign` | indirimler, kuponlar, promosyonlar | Campaign, Coupon, CouponUsage |
| bildirim | `module.notification` | e-posta, SMS, push bildirim | NotificationTemplate, NotificationLog |
| değerlendirme | `module.review` | ürün yorumları, puanlama, moderasyon | Review, ReviewImage |
| fatura | `module.invoice` | e-Fatura, e-Arşiv, GİB entegrasyonu | Invoice |
| analitik | `module.analytics` | dashboard, raporlama, KPI metrikleri | DailyMetrics, ProductMetrics |

### altyapı modülü

| modül | paket | sorumluluk | temel bileşen |
|-------|-------|------------|---------------|
| arama | `module.search` | Elasticsearch indeksleme, arama sorguları, autocomplete, faceted search, pg_trgm fallback | SearchService, SearchIndexListener, SearchController, FallbackSearchRepository |

Arama modülü bir iş modülü değildir -- tenant bazında açılıp kapatılmaz, her zaman aktiftir. Herhangi bir iş modülünün entity'sine doğrudan erişmez; domain event'leri dinleyerek indeksi günceller. Faz 6'da kurulur.

### modüller nasıl iletişim kurar?

Modüller birbirinin koduna doğrudan erişemez. İki yol vardır:

1. Senkron sorgu -- `{Modül}ModuleApi` interface'i üzerinden (ör: `ProductModuleApi.getProductInfo(id)`)
2. Asenkron olay -- `DomainEvent` yayınlama/dinleme (ör: `PaymentCompleted` yayınlanır, Order durumu güncellenir)

```
Sipariş Modülü                          Ödeme Modülü
┌──────────────┐                       ┌──────────────┐
│ OrderService │─── OrderCreated ──▶   │PaymentService│
│              │◀── PaymentCompleted ──│              │
│              │                       │              │
│              │── ProductModuleApi ──▶ │              │
│              │   .getProductInfo()   │              │
└──────────────┘                       └──────────────┘
                                              │
                                    InventoryModuleApi
                                    .checkStock()
                                              │
                                       ┌──────▼───────┐
                                       │  Envanter     │
                                       │  Modülü       │
                                       └──────────────┘
```

---

## multi-tenant nasıl çalışır?

Her HTTP isteğinde `TenantContext` otomatik olarak set edilir (JWT token'dan veya subdomain'den). Tüm entity'ler `BaseEntity`'den miras alır ve `tenantId` alanını otomatik taşır.

```
                İstek akışı:
Müşteri → Nginx → TenantFilter → TenantContext.set(42)
                                        │
                  PostgreSQL RLS: ───────▼──────────
                  SET app.current_tenant_id = 42;
                  SELECT * FROM products;
                  -- Otomatik: WHERE tenant_id = 42
```

Bir mağazanın verisi başka mağazadan asla görülemez. Bu izolasyon hem uygulama katmanında (TenantContext) hem veritabanı katmanında (RLS) sağlanır.

---

## teknoloji yığını

| katman | teknoloji | versiyon | kullanım amacı |
|--------|-----------|----------|----------------|
| backend | Spring Boot | 3.2+ (Java 21) | uygulama framework'ü, virtual threads |
| veritabanı | PostgreSQL | 16+ | ana veri deposu, RLS, JSONB, full-text search |
| önbellek | Redis | 7+ | cache, session, distributed lock, realtime metrikler |
| dosya depolama | MinIO | -- | S3 uyumlu nesne depolama (ürün görselleri) |
| arama | Elasticsearch | 8+ | ürün arama, filtreleme |
| mesajlaşma | Spring Events / RabbitMQ | -- | modüller arası event iletişimi |
| frontend | Thymeleaf + Tailwind CSS | Vite ile | server-side rendering, SEO dostu |
| konteyner | Docker + Kubernetes | -- | dağıtım ve orkestrasyon |
| CI/CD | GitHub Actions | -- | otomatik build, test, deploy |

### geliştirme ortamı

Tüm dış bağımlılıklar (PostgreSQL, Redis, Elasticsearch, MinIO, RabbitMQ) Docker Compose ile tek komutla ayağa kalkar. Geliştirici makinesine bu servislerin ayrı kurulması gerekmez.

```
docker-compose.yml servisleri:
├── postgres:16     ← port 5432, RLS aktif, pg_trgm extension yüklü
├── redis:7         ← port 6379
├── elasticsearch:8 ← port 9200, single-node geliştirme modu
├── minio           ← port 9000 (API) + 9001 (console)
└── rabbitmq:3      ← port 5672 (AMQP) + 15672 (management)

Başlatma: docker compose up -d
Durdurma: docker compose down
Veri sıfırlama: docker compose down -v
```

Testlerde Testcontainers kullanılır -- test sırasında her servis için izole container ayağa kalkar, test bitince yok edilir. CI pipeline'da da aynı Testcontainers altyapısı çalışır.

Detaylar: `docs/guides/developer/getting-started.md`

| faz | katman | ne üretilir | kural |
|-----|--------|-------------|-------|
| faz 0 | backend | `common/` paketi (BaseEntity, DomainEvent, ApiResponse, TenantContext) | tüm proje için 1 kez |
| faz 1 | backend | entity sınıfları + migration SQL | her entity `extends BaseEntity` |
| faz 2 | backend | repository interface'leri + projection'lar | özel sorgular, sayfalama |
| faz 3 | backend | domain service + event sınıfları + exception'lar | iş kuralları entity içinde, çapraz kural service'te |
| faz 4 | backend | controller + DTO + mapper + application service | HTTP katmanı, validasyon |
| faz 5 | backend | event listener + module API impl + config + ImageProcessingService | modüller arası bağlantılar, görsel işleme altyapısı |
| faz 6 | backend | Elasticsearch entegrasyonu, arama servisi, senkronizasyon, pg_trgm fallback | fuzzy match, Türkçe stemming, faceted search |
| faz 7 | backend | unit + integration + tenant izolasyon + concurrency + arama testleri | coverage > %80 |
| faz 8 | frontend | design token, responsive altyapı, layout/fragment yapısı, i18n, a11y temeli | mobile-first, WCAG 2.1 AA, logical properties |
| faz 9 | frontend | görsel pipeline (blur-up), lazy loading, critical CSS, code splitting, cache | Core Web Vitals hedefleri, bundle bütçeleri |
| faz 10 | frontend | modül bazlı view, arama UX (autocomplete + sonuç sayfası), Playwright E2E test | layout sistemi üzerine inşa, tüm akışlar 3 breakpoint'ta |

Faz 0-5 her modül için tekrarlanan standart katmanlardır.
