<div align="center">

# Matchday — Vertical Slice TODO

**Vertical Slice Architecture və Hangfire-i real nümunə üzərində öyrənmək üçün hazırlanmış TODO tətbiqi**

![.NET](https://img.shields.io/badge/.NET-8-512BD4?logo=dotnet&logoColor=white)
![React](https://img.shields.io/badge/React-19-61DAFB?logo=react&logoColor=black)
![TypeScript](https://img.shields.io/badge/TypeScript-5-3178C6?logo=typescript&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-EF%20Core-CC2927?logo=microsoftsqlserver&logoColor=white)
![Hangfire](https://img.shields.io/badge/Hangfire-1.8-CC3333)
![License](https://img.shields.io/badge/license-MIT-green)

</div>

---

## 📌 Haqqında

**Matchday** gündəlik tapşırıqları əlavə etmək, redaktə etmək və tamamlamaq üçün TODO tətbiqidir.
Backend (.NET 8) və frontend (React 19) eyni repozitoriyadadır.

Layihənin əsas məqsədi **Vertical Slice Architecture** yanaşmasını və **Hangfire** ilə arxa plan işlərini oxunaqlı, sadə kodla göstərməkdir.
MediatR, AutoMapper və FluentValidation **istifadə olunmur** — hər şey açıq və izlənilə biləndir.

---

## ✨ Xüsusiyyətlər

- 🔐 **JWT autentifikasiya** — qeydiyyat, giriş, çıxış, şifrə bərpası; səhifə yenilənəndə sessiyanın bərpası
- 👤 **Hər istifadəçiyə ayrıca tapşırıqlar** — başqasının tapşırığı `404` qaytarır
- ✅ **Tapşırıqlar** — yaratmaq, başlığı dəyişmək, tamamlamaq, geri aktiv etmək, silmək
- 🔎 **Filtrlər** — Hamısı / Meydanda / Qol və qalan aktiv tapşırıqların sayı
- ⚙️ **Hangfire işləri** — yeni tapşırıq bildirişi və hər saat köhnə tamamlanmış işlərin təmizlənməsi
- 🗄️ **SQL Server + EF Core Code First** migration-ları
- 📱 **Azərbaycan dilində mobil uyğun interfeys** — yüklənmə, boş siyahı və xəta vəziyyətləri
- 🧪 **Testlər və CI** — xUnit inteqrasiya testləri, GitHub Actions

---

## 🏗️ Arxitektura: Vertical Slice

Ənənəvi "qat" yanaşmasında (Controller → Service → Repository) bir funksiyanın kodu bir neçə qovluğa paylanır.
**Vertical Slice**-da isə bir funksiyanın hər şeyi — endpoint, sorğu modeli və məntiq — **bir faylda** olur.

```mermaid
flowchart LR
    subgraph Layered["Qatlı arxitektura"]
        direction TB
        C[Controllers] --> S[Services] --> R[Repositories]
    end
    subgraph Slices["Vertical Slice"]
        direction TB
        F1[CreateTodo<br/>endpoint + request + handler]
        F2[ToggleTodo<br/>endpoint + request + handler]
        F3[Login<br/>endpoint + request + handler]
    end
```

Hər feature eyni şablona əməl edir:

```text
Features/Todos/CreateTodo/CreateTodo.cs
  └── static class CreateTodo
        ├── record Request        ← sorğu modeli
        ├── class Handler         ← məntiq (DI ilə yaradılır)
        └── MapEndpoint(...)      ← HTTP ünvanı
```

---

## 🧰 Texnologiyalar

| Sahə | Texnologiya |
|---|---|
| Backend | ASP.NET Core 8 Minimal APIs |
| Verilənlər bazası | SQL Server, EF Core 8 (Code First) |
| Arxa plan işləri | Hangfire (InMemory storage) |
| Autentifikasiya | JWT Bearer (HS256), PBKDF2-SHA256 parol hash-i |
| API sənədləri | Swagger (Development) |
| Frontend | React 19, TypeScript, Vite |
| Testlər | xUnit, `WebApplicationFactory`, SQLite |
| CI | GitHub Actions |

---

## 📁 Layihə strukturu

```text
VerticalSliceArch/
├── backend/
│   ├── src/TodoApi/
│   │   ├── Common/            Todo, User, AppDbContext, parol və JWT xidmətləri
│   │   ├── Composition/       Feature handler-lərinin qeydiyyatı
│   │   ├── Features/
│   │   │   ├── Auth/          Register, Login, Logout, Me, ForgotPassword, ResetPassword
│   │   │   ├── Todos/         GetTodos, CreateTodo, UpdateTodo, ToggleTodo, DeleteTodo
│   │   │   └── Jobs/          TodoCreatedNotification, CleanupCompletedTodos
│   │   ├── Migrations/
│   │   └── Program.cs
│   ├── tests/TodoApi.Tests/
│   └── requests.http          Nümunə HTTP sorğuları
├── frontend/src/
│   ├── api/                   todoApi, authApi
│   ├── auth/                  AuthContext, tokenStorage
│   ├── pages/                 Login, Register
│   └── components/            Forma, siyahı, filtrlər
├── docs/                      Qərarlar, araşdırmalar, əvvəlki demonun arxivi
└── .github/workflows/         CI
```

---

## 🚀 İşə salma

### Tələblər

- [.NET 8 SDK](https://dotnet.microsoft.com/download/dotnet/8.0)
- Node.js 22.13+ və npm
- SQL Server (Express da olar)

### 1. Verilənlər bazası

`backend/src/TodoApi/appsettings.json` faylında `ConnectionStrings:TodoDatabase` dəyərini öz serverinə uyğunlaşdır, məsələn:

```text
Server=localhost;Database=TodoDb;Trusted_Connection=True;TrustServerCertificate=True
```

Və ya mühit dəyişəni ilə: `ConnectionStrings__TodoDatabase`. Development mühitində migration-lar açılışda avtomatik tətbiq olunur.

### 2. JWT sirri (bir dəfə)

```powershell
$bytes = New-Object byte[] 48
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)
dotnet user-secrets set "Jwt:Secret" ([Convert]::ToBase64String($bytes)) --project backend/src/TodoApi
dotnet user-secrets set "Jwt:Issuer" "Matchday" --project backend/src/TodoApi
dotnet user-secrets set "Jwt:Audience" "MatchdayFrontend" --project backend/src/TodoApi
dotnet user-secrets set "Jwt:ExpiryMinutes" "60" --project backend/src/TodoApi
```

> [!IMPORTANT]
> Sirr repoda saxlanmır — `appsettings.json`-da yalnız boş yer tutucu var.

### 3. Backend

```bash
dotnet run --project backend/src/TodoApi --launch-profile http
```

### 4. Frontend

```bash
cd frontend
npm install
cp .env.example .env        # VITE_API_URL=http://localhost:5000
npm run dev
```

### Ünvanlar

| Xidmət | URL |
|---|---|
| Frontend | http://localhost:5173 |
| API | http://localhost:5000/api/todos |
| Swagger (Development) | http://localhost:5000/swagger |
| Hangfire dashboard (Development) | http://localhost:5000/hangfire |

---

## 🔌 API endpoint-ləri

| Metod | URL | Təsvir |
|---|---|---|
| `POST` | `/api/auth/register` | Hesab yaradır — `201` |
| `POST` | `/api/auth/login` | Token və istifadəçi məlumatı — `200` |
| `POST` | `/api/auth/logout` | Hesabın bütün JWT sessiyalarını ləğv edir |
| `GET` | `/api/auth/me` | Cari istifadəçi (Bearer tələb edir) |
| `POST` | `/api/auth/forgot-password` | Şifrə bərpası sorğusu |
| `POST` | `/api/auth/reset-password` | Yeni şifrə təyin edir, köhnə sessiyaları ləğv edir |
| `GET` | `/api/todos?filter=all` | Cari istifadəçinin tapşırıqları (`all`, `active`, `completed`) |
| `POST` | `/api/todos` | Tapşırıq yaradır — `201` |
| `PUT` | `/api/todos/{id}` | Başlığı yeniləyir — `200` |
| `PATCH` | `/api/todos/{id}/toggle` | Tamamlanma vəziyyətini dəyişir — `200` |
| `DELETE` | `/api/todos/{id}` | Silir — `204` |

Qaydalar: tokensiz sorğu `401`, başqasının tapşırığı `404`, boş və ya 200 simvoldan uzun başlıq `400`.
Nümunə sorğular: [`backend/requests.http`](backend/requests.http).

---

## ⚙️ Hangfire işləri

| İş | Nə vaxt | Nə edir |
|---|---|---|
| `TodoCreatedNotification` | Yeni tapşırıq yaradılanda | Konsola bildiriş yazır |
| `cleanup-completed-todos` | Hər saatın başında (UTC) | 7 gündən köhnə tamamlanmış tapşırıqları silir |

Hangfire **InMemory** storage işlədir — növbə və tarixçə restartda itir, SQL Server-dəki tapşırıqlar isə qalır.

---

## 🔒 Təhlükəsizlik qeydləri

- Parollar **PBKDF2-SHA256**, 600 000 iterasiya və hər parol üçün təsadüfi salt ilə saxlanır
- Token HS256 ilə imzalanır, 60 dəqiqə yaşayır
- Frontend tokeni `sessionStorage`-də saxlayır — tab bağlananda sessiya bitir (sadə yanaşmadır, XSS riskinə qarşı real layihədə HttpOnly cookie daha yaxşıdır)
- Swagger və Hangfire dashboard yalnız Development mühitində açılır; dashboard-un ayrıca giriş nəzarəti yoxdur

---

## 🧪 Build və test

```bash
dotnet build backend/src/TodoApi/TodoApi.csproj
dotnet test backend/tests/TodoApi.Tests/TodoApi.Tests.csproj
cd frontend && npm ci && npm run build && npm run lint && npm test
```

Eyni addımlar hər push-da **GitHub Actions** ilə işləyir.

---

## 📄 Lisenziya

[MIT](LICENSE)
