# نادي سوتير الافتراضي | Sotair Virtual Club

مشروع ASP.NET Core MVC (.NET 8) — نسخة ديناميكية من الموقع الثابت الأصلي.

## التقنيات
| المكون | التقنية |
|---|---|
| Framework | ASP.NET Core MVC .NET 8 |
| Backend | C# |
| ORM | Entity Framework Core 8 |
| Database | SQL Server (LocalDB افتراضيًا) |
| Authentication | ASP.NET Core Identity (أدوار: Admin / Member) |
| Frontend | Bootstrap 5 (RTL/LTR) |
| Charts | Chart.js |
| Languages | Arabic + English (زر تبديل + حفظ الاختيار في Cookie) |

## المتطلبات
1. .NET 8 SDK
2. SQL Server أو LocalDB (يجي مع Visual Studio)
3. أداة EF: `dotnet tool install --global dotnet-ef --version 8.*`

## التشغيل
```bash
cd Sotair
dotnet restore
dotnet ef migrations add InitialCreate
dotnet run
```
أول تشغيل بينشئ الداتابيز `SotairVirtualClub` تلقائيًا ويحط فيها المراكز (8) وأنواع العضوية (4) وبنود اللائحة (16) + حساب الأدمن.

لو عايزة SQL Server عادي: عدّلي `ConnectionStrings:DefaultConnection` في `appsettings.json`.

## حساب الأدمن
- البريد: `admin@sotair.club`
- الباسورد: `Admin@123`  (غيّريه من `appsettings.json` قبل أي نشر)

## هيكل المشروع (MVC)
```
Models/        الكيانات: Center, MembershipType, BylawArticle, JoinRequest, ContactMessage, ApplicationUser
Data/          AppDbContext + SeedData (البيانات الأولية)
Controllers/   Home (صفحات الموقع) | Join (استمارة الانضمام) | Account (تسجيل/دخول) | Admin (لوحة التحكم)
Views/         صفحات Razor
ViewModels/    نماذج الفورمز (Validation)
Services/      LanguageService (عربي/إنجليزي)
wwwroot/       css, js, logo, فيلم النادي
```

## الصفحات
- الموقع: الرئيسية، عن النادي، المراكز، العضوية، اللائحة (Accordion)، فيلم النادي، تواصل معنا
- الزائر: استمارة الانضمام، إنشاء حساب/دخول، "طلباتي" وحالتها
- الأدمن: داشبورد Chart.js (3 رسوم)، إدارة طلبات الانضمام (قبول/رفض)، إدارة المراكز (CRUD)، رسائل التواصل

## نقاط تنفع في المناقشة
- **Client–Server**: المتصفح بيبعت Request → Controller → EF Core → SQL Server → View بيرجع HTML.
- **Identity**: تشفير الباسوردات وإدارة الجلسات، و`[Authorize(Roles="Admin")]` بيحمي لوحة التحكم.
- **Anti-forgery**: كل الفورمز فيها `ValidateAntiForgeryToken`.
- **Validation**: Data Annotations على السيرفر + jQuery Validation على العميل.
- **ViewModels**: عشان نمنع Over-posting.
