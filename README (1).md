# MyShop

**Mikroservis tabanlı e-ticaret uygulaması — dağıtık sistemler vaka çalışması**

[Türkçe](README.md) · [English](README.en.md)

`C#` · `.NET 6 (mevcut altyapı)` · `ASP.NET Core` · `Ocelot` · `IdentityServer4` · `JWT` · `MongoDB` · `Redis` · `SQL Server` · `EF Core` · `Dapper` · `CQRS` · `MediatR` · `AutoMapper`

MyShop, e-ticaret iş alanlarını ayrı API projelerine ayıran bir uygulamadır. Katalog, sepet, sipariş, kargo, indirim ve yorum işlevleri; merkezi kimlik doğrulama, API Gateway ve MVC ön yüz ile birlikte ele alınır. Payment ve Images projeleri henüz başlangıç şablonu seviyesindedir.

> **Proje durumu:** Geliştirme ve mimari inceleme amaçlı mevcut uygulama. Uçtan uca çalışma, yük altında ölçeklenebilirlik, konteyner orkestrasyonu ve üretim güvenliği doğrulanmış değildir. .NET 6 ve IdentityServer4 altyapısının modernizasyonu planlanmaktadır. Canlı ortama doğrudan dağıtmayın.

## İçindekiler

- [Proje kapsamı](#proje-kapsamı)
- [Mimari](#mimari)
- [Servisler ve veri erişimi](#servisler-ve-veri-erişimi)
- [API Gateway ve endpoint örnekleri](#api-gateway-ve-endpoint-örnekleri)
- [Kimlik doğrulama](#kimlik-doğrulama)
- [CQRS ve MediatR](#cqrs-ve-mediatr)
- [Proje yapısı](#proje-yapısı)
- [Yerel kurulum](#yerel-kurulum)
- [Modernizasyon yol haritası](#modernizasyon-yol-haritası)

## Proje kapsamı

| 8 | 6 | 2 | 1 | 1 |
| --- | --- | --- | --- | --- |
| Servis projesi | İş alanı API'si | Başlangıç şablonu | API Gateway | Identity Server |

- Katalog: ürünler, kategoriler, markalar, ürün detayları, ürün görselleri, kampanyalar ve içerik yönetimi.
- Sepet: kullanıcı bazlı sepet okuma, kaydetme ve silme.
- Sipariş: adres, sipariş ve sipariş detayları için command/query yapıları.
- Kargo: şirket, müşteri, detay ve operasyon kayıtları için katmanlı işlevler.
- İndirim: kupon CRUD işlemleri.
- Yorum: ürün yorumları ve ürün bazlı yorum sorguları.
- MVC ön yüz: katalog, ürün listesi, alışveriş sepeti, giriş/kayıt ve yönetim ekranları için controller ve servis yapıları.
- Payment ve Images: ayrı API projeleri mevcut; gerçek ödeme iş akışı ve dosya/görsel yönetimi henüz gösterilmiş değildir.

## Mimari

Aşağıdaki diyagram kaynak kodundaki Gateway yönlendirmelerini, servis projelerini ve incelenen veri erişim yapılarını özetler. Her servisin çalışma zamanında erişilebilir olduğu anlamına gelmez.

```mermaid
flowchart TD
    UI[ASP.NET Core MVC WebUI] --> GW[Ocelot API Gateway]
    UI --> ID[IdentityServer4]
    GW -. JWT validation .-> ID
    GW --> CAT[Catalog API]
    GW --> BAS[Basket API]
    GW --> ORD[Order API]
    GW --> CAR[Cargo API]
    GW --> DIS[Discount API]
    GW --> COM[Comment API]
    GW -. configured route .-> PAY[Payment - scaffold]
    GW -. configured route .-> IMG[Images - scaffold]
    CAT --> M[(MongoDB)]
    BAS --> R[(Redis)]
    ORD --> SQL1[(SQL Server)]
    CAR --> SQL2[(SQL Server)]
    DIS --> SQL3[(SQL Server)]
    COM --> SQL4[(SQL Server)]
```

Servislerin ayrı proje ve veri erişim yapıları, iş alanı sınırlarının incelenmesine olanak sağlar. Dağıtık transaction, event-driven mesajlaşma ve servis keşfi bu dokümantasyonda tamamlanmış özellik olarak sunulmaz.

## Servisler ve veri erişimi

| Servis | İş alanı | Veri erişimi / teknik yaklaşım | Durum |
| --- | --- | --- | --- |
| Catalog | Ürün, kategori, marka, katalog içerikleri | MongoDB.Driver, AutoMapper, DTO | İş alanı API'si |
| Basket | Kullanıcı sepeti | Redis, JWT, DTO | İş alanı API'si |
| Order | Adres, sipariş, sipariş detayları | SQL Server, EF Core, repository, CQRS, MediatR | İş alanı API'si |
| Cargo | Kargo şirketi, müşteri, detay, operasyon | SQL Server, EF Core, N-Layer | İş alanı API'si |
| Discount | İndirim kuponları | SQL Server, Dapper context ve EF Core yapılandırması | İş alanı API'si |
| Comment | Ürün yorumları | SQL Server, EF Core | İş alanı API'si |
| Payment | Ödeme için ayrılmış proje | ASP.NET Core Web API başlangıç şablonu | Geliştirilecek |
| Images | Görsel yönetimi için ayrılmış proje | ASP.NET Core Web API başlangıç şablonu | Geliştirilecek |

Teknoloji eşleştirmeleri seçili `Program.cs`, context ve proje dosyalarından çıkarılmıştır. Veritabanı ayrımı, veri bütünlüğü ve servis izolasyonu gerçek çalıştırma ile ayrıca test edilmelidir.

## API Gateway ve endpoint örnekleri

`ApiGateway/MyShop.OcelotGateway/ocelot.json` içinde tanımlı üst yollar `/api/{everything}` biçimindeki alt servis yollarına yönlendirilir. Gateway yapılandırmasında kimlik doğrulama şeması `OcelotAuthenticationScheme` kullanılır.

| Gateway yolu | Hedef HTTP portu |
| --- | ---: |
| `/services/catalog/{everything}` | 7070 |
| `/services/discount/{everything}` | 7071 |
| `/services/order/{everything}` | 7072 |
| `/services/cargo/{everything}` | 7073 |
| `/services/basket/{everything}` | 7074 |
| `/services/comment/{everything}` | 7075 |
| `/services/payment/{everything}` | 7076 |
| `/services/images/{everything}` | 7077 |

Gateway: `http://localhost:5000` · IdentityServer: `http://localhost:5001` · MVC HTTP profili: `http://localhost:5118`.

> `PortNumbers.txt` Images için 7076 gösterir; Gateway ve Images HTTP launch profile ise 7077 kullanır. Bu dokümanda 7077 esas alınmıştır. Payment ve Images başlangıç controller'ları `/WeatherForecast` yolunu kullanır; Gateway'in `/api/...` şablonuyla uyumu ayrıca düzeltilmelidir.

### Seçili controller uç noktaları

Aşağıdaki yollar doğrudan ilgili servisin controller route tanımlarından alınmıştır; eksiksiz bir OpenAPI sözleşmesi değildir. POST/PUT işlemlerinin DTO/command gövdeleri ilgili controller dosyalarındadır.

| Servis | HTTP | Doğrudan API yolu |
| --- | --- | --- |
| Catalog | GET, POST, PUT, DELETE | `/api/Products`, `/api/Categories` |
| Catalog | GET | `/api/Products/{id}`, `/api/Products/ProductListWithCategory`, `/api/Products/ProductListWithCategoryByCategoryId?id={id}` |
| Basket | GET, POST, DELETE | `/api/Baskets` |
| Discount | GET, POST, PUT, DELETE | `/api/Discounts` |
| Order | GET, POST, PUT, DELETE | `/api/Orderings`, `/api/Addresses` |
| Cargo | GET, POST, PUT, DELETE | `/api/CargoCompanies` |
| Comment | GET, POST, PUT, DELETE | `/api/Comments` |
| Comment | GET | `/api/Comments/CommentListByProductId?id={id}` |
| Identity | GET | `/api/Users/GetUser` |

Örnek Gateway çağrısı: `GET http://localhost:5000/services/catalog/Products` (geçerli token ve uygun servis yapılandırması gerekir).

## Kimlik doğrulama

- IdentityServer4 ve ASP.NET Core Identity yapılandırması ayrı projede bulunur.
- İncelenen servislerde JWT Bearer doğrulaması ve Gateway authentication scheme kullanımı vardır.
- WebUI, `IHttpClientFactory` üzerinden typed HTTP client kayıtları ve token message handler'ları kullanır. Client credentials ve resource owner password tabanlı handler'lar mevcut altyapının parçalarıdır.
- Kimlik doğrulama bulunması, tüm endpoint'lerde doğru rol ve kayıt sahipliği kontrolünün sağlandığı anlamına gelmez. Özellikle `CommentsController` üzerindeki `AllowAnonymous` kapsamı yeniden değerlendirilmelidir.
- Resource owner password yaklaşımı ve IdentityServer4 modernizasyon hedefidir. Yeni uygulamalarda güncel, desteklenen kimlik altyapısı ve uygun OAuth/OIDC akışları tercih edilmelidir.

## CQRS ve MediatR

Order modülü Domain, Application, Persistence ve Web API projelerine ayrılmıştır. `OrderingsController` sorgu ve değişiklik işlemlerini ayrı action'lar ve command/query yapılarıyla sunar. Order Web API başlangıcında repository ve handler kayıtları, Application projesinde MediatR bağımlılığı bulunur.

```csharp
// Order Web API / Program.cs — kaynak koddan seçili DI kayıtları
builder.Services.AddDbContext<OrderContext>();
builder.Services.AddScoped(typeof(IRepository<>), typeof(Repository<>));
builder.Services.AddApplicationService(builder.Configuration);
builder.Services.AddScoped<GetAddressQueryHandler>();
builder.Services.AddScoped<CreateAddressCommandHandler>();
```

Bu yaklaşım, okuma/yazma sorumluluklarının ayrılmasını ve iş mantığının controller dışında organize edilmesini incelemek için uygundur. Event sourcing veya ayrı okuma/yazma veritabanı kullanımı doğrulanmış değildir.

## Proje yapısı

```text
MyShop/
├── ApiGateway/MyShop.OcelotGateway/
├── IdentityServer/MyShop.IdentityServer/
├── Frontends/
│   ├── MyShop.DtoLayer/
│   └── MyShop.WebUI/
├── Services/
│   ├── Catalog/MyShop/
│   ├── Basket/MyShop.Basket/
│   ├── Discount/MyShop/
│   ├── Comment/MyShop.Comment/
│   ├── Cargo/
│   │   ├── MyShop.Cargo.Business/
│   │   ├── MyShop.Cargo.DataAccess/
│   │   ├── MyShop.Cargo.Dto/
│   │   ├── MyShop.Cargo.EntityLayer/
│   │   └── MyShop.Cargo.WebApi/
│   ├── Order/
│   │   ├── Core/MyShop.Order.Application/
│   │   ├── Core/MyShop.Order.Domain/
│   │   ├── Infastructure/MyShop.Order.Persistence/
│   │   └── Presentation/MyShop.Order.WebApi/
│   ├── Payment/MyShop.Payment/
│   └── Images/MyShop.Images/
├── PortNumbers.txt
└── MyShop.sln
```

## Yerel kurulum

> Bu adımlar kaynak yapısından oluşturulmuş bir başlangıç rehberidir; derleme ve uçtan uca kurulum bu incelemede test edilmemiştir. Mevcut .NET 6 altyapısı destek dışıdır; yalnızca izole yerel geliştirme ortamında değerlendirin.

### Gereksinimler

- Mevcut projelerle uyumlu .NET 6 SDK/runtime; Visual Studio veya .NET CLI.
- SQL Server, MongoDB ve Redis yerel/test örnekleri.
- Geliştirme ortamına özel bağlantı ve OAuth istemci ayarları.

```bash
git clone https://github.com/cemreeryilmaz/MyShop.git
cd MyShop
dotnet restore MyShop.sln
dotnet build MyShop.sln
```

### Yapılandırma

1. Catalog projesindeki `DatabaseSettings` ve Basket projesindeki `RedisSettings` değerlerini yerel örneklerinize uyarlayın.
2. SQL Server kullanan servislerin `DbContext` ve bağlantı ayarlarını gözden geçirin; mevcut sabit bağlantı dizelerini güvenli yerel yapılandırmaya taşıyın.
3. IdentityServer'ın veritabanı, istemci, scope ve secret ayarlarını; WebUI'daki `ClientSettings` ve `ServiceApiSettings` ile uyumlu hale getirin. Gerçek secret/parolaları Git'e eklemeyin. Gerekirse daha önce yayımlanmış kimlik bilgilerini değiştirin.
4. Gerekli EF Core şemalarını her ilgili proje için migration durumunu kontrol ederek hazırlayın. MongoDB ve Redis bağlantılarını doğrulayın.
5. Gateway'in port, scheme, host ve token authority ayarlarını servis launch profile'larıyla eşleştirin.

### Başlatma sırası (önerilen)

Her komutu ayrı terminalde çalıştırın. Gerektiğinde proje bazındaki `Properties/launchSettings.json` ve HTTPS ayarlarını inceleyin. Aşağıdaki HTTP adresleri yerel Gateway port planını esas alır.

```bash
dotnet run --project IdentityServer/MyShop.IdentityServer --urls http://localhost:5001
dotnet run --project Services/Catalog/MyShop --urls http://localhost:7070
dotnet run --project Services/Discount/MyShop --urls http://localhost:7071
dotnet run --project Services/Order/Presentation/MyShop.Order.WebApi --urls http://localhost:7072
dotnet run --project Services/Cargo/MyShop.Cargo.WebApi --urls http://localhost:7073
dotnet run --project Services/Basket/MyShop.Basket --urls http://localhost:7074
dotnet run --project Services/Comment/MyShop.Comment --urls http://localhost:7075
dotnet run --project ApiGateway/MyShop.OcelotGateway --urls http://localhost:5000
dotnet run --project Frontends/MyShop.WebUI --urls http://localhost:5118
```

Payment (7076) ve Images (7077) yalnızca şablon modüllerini incelemek için ayrıca başlatılabilir. Geliştirme Swagger arayüzleri, token alma ve servis çağrıları ayrı ayrı doğrulanmalıdır. Docker Compose kurulumu veya tek komutla başlatma henüz belgelenmiş değildir.

## Modernizasyon yol haritası

- [ ] Desteklenen güncel .NET LTS sürümüne geçiş ve bağımlılık güncellemeleri.
- [ ] IdentityServer4 ve legacy token akışlarının güvenli, desteklenen alternatiflerle değiştirilmesi.
- [ ] Secret taraması (Git geçmişi dahil), yapılandırma ayrımı, endpoint bazlı yetki ve sahiplik kontrolleri.
- [ ] Gateway/launch profile uyumu ve otomatik entegrasyon testleri.
- [ ] Payment ve Images modüllerinin işlevsel hale getirilmesi.
- [ ] Dockerfile ve Docker Compose, health check ve servis başlatma rehberi.
- [ ] Timeout, retry, circuit breaker, yapılandırılmış log ve dağıtık izleme.
- [ ] Gerektiği yerde mesajlaşma, idempotency ve veri tutarlılığı stratejileri.
- [ ] Unit/integration testleri ve CI pipeline.
- [ ] Gerçek uygulama ekran görüntüleri, smoke test ve performans ölçümleri.

## Görseller ve doğrulama

Repository ağacında ayrılmış bir proje ekran görüntüsü seti doğrulanmadığından bu README kırık görsel bağlantıları içermez. Social Preview tanıtım görseli gerçek çalışma ekranı veya yük testi kanıtı değildir.

---

**Geliştirici:** [Cemre Eryılmaz](https://github.com/cemreeryilmaz) · [LinkedIn](https://www.linkedin.com/in/cemreeryilmaz/)
