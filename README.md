
# Учебные проекты производственной практики

Репозиторий содержит три учебных проекта, разработанных в рамках производственной практики.

## 🛠 Технологический стек

![C#](https://img.shields.io/badge/C%23-512BD4?style=for-the-badge&logo=csharp&logoColor=white)
![.NET 8](https://img.shields.io/badge/.NET%208-512BD4?style=for-the-badge&logo=dotnet&logoColor=white)
![Windows Forms](https://img.shields.io/badge/Windows%20Forms-0078D6?style=for-the-badge&logo=windows&logoColor=white)
![SQL Server](https://img.shields.io/badge/SQL%20Server-CC2927?style=for-the-badge&logo=microsoftsqlserver&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![Visual Studio](https://img.shields.io/badge/Visual%20Studio%202022-5C2D91?style=for-the-badge&logo=visualstudio&logoColor=white)

---

## 📑 Содержание

- [ООО «Обувь»](#-ооо-обувь)
- [ООО «Цветы»](#-ооо-цветы)
- [Глазки-save](#-глазки-save)
- [Требования](#требования)

---

## 👞 ООО «Обувь»

Информационная система магазина обуви.

**Технологии:** C#, Windows Forms, .NET 8, Microsoft SQL Server 2022, ADO.NET.

### Функционал

- Авторизация пользователей с разграничением ролей.
- Просмотр каталога товаров.
- Поиск, фильтрация и сортировка товаров.
- Просмотр заказов.
- Управление товарами в соответствии с правами доступа.

### Структура проекта

```text
ObuvApp/
├── Forms/
├── Services/
├── Resources/
└── ObuvApp.csproj

Database/
└── ObuvDB.sql

Documentation/
├── ER_Diagram.pdf
└── Report.docx

ImportSource/
```

### Запуск

1. Открыть SQL Server Management Studio.
2. Выполнить скрипт `Database/ObuvDB.sql`.
3. Проверить строку подключения в `ObuvApp/Services/Db.cs`.
4. Открыть `ObuvApp/ObuvApp.csproj` в Visual Studio 2022.
5. Восстановить NuGet-пакет `Microsoft.Data.SqlClient`.
6. Запустить приложение клавишей `F5`.

---

## 🌸 ООО «Цветы»

Настольное приложение для управления каталогом товаров и заказами.

**Технологии:** C#, Windows Forms, .NET 8, SQLite, xUnit.

### Функционал

- Авторизация и разграничение ролей.
- Просмотр каталога товаров.
- Поиск, фильтрация и сортировка.
- Добавление, редактирование и удаление товаров.
- Работа с изображениями.
- Оформление заказа с выбором пункта выдачи.
- CAPTCHA после неудачной попытки входа.
- Модульное тестирование.

### Структура проекта

```text
FlowerShop.Desktop/
FlowerShop.Calculations/
FlowerShop.Tests/
```

### Запуск

```powershell
dotnet restore .\FlowerShop.Desktop\FlowerShop.Desktop.csproj
dotnet run --project .\FlowerShop.Desktop\FlowerShop.Desktop.csproj
```

### Запуск тестов

```powershell
dotnet test .\FlowerShop.Tests\FlowerShop.Tests.csproj
```

При первом запуске автоматически создаётся SQLite-база данных `Data/flowers.db`, папка `Images` и демонстрационные записи.

### Тестовые учётные записи

| Роль | Логин | Пароль |
|---|---|---|
| Администратор | `admin` | `admin123` |
| Менеджер | `manager` | `manager123` |
| Клиент | `client` | `client123` |

---

## 💜 Глазки-save

Приложение для работы с агентами и историей реализации продукции.

**Технологии:** C#, Windows Forms, .NET 8, Microsoft SQL Server.

### Функционал

- Просмотр списка агентов.
- Поиск по названию и ИНН.
- Добавление агентов.
- Редактирование информации об агентах.
- Удаление агентов.
- Просмотр истории реализации продукции.
- Удаление записей из истории реализации.
- Загрузка изображений агентов.

### Структура проекта

```text
GGlazkiSave/
Database/
Resources/
└── agents/
Docs/
```

### Запуск

1. Выполнить `Database/00_create_database.sql` в SSMS.
2. Выполнить `Database/01_import_data.sql`.
3. Открыть `GGlazkiSave/GGlazkiSave.csproj` в Visual Studio 2022.
4. Проверить строку подключения в `GGlazkiSave/appsettings.json`.
5. Восстановить NuGet-пакеты.
6. Запустить приложение через `F5`.

### Строка подключения

```text
Server=localhost;Database=GlazkiSave;Trusted_Connection=True;TrustServerCertificate=True;
```

Для SQL Server Express:

```text
Server=localhost\SQLEXPRESS;Database=GlazkiSave;Trusted_Connection=True;TrustServerCertificate=True;
```

---

## ⚙️ Требования

| Инструмент | Назначение |
|---|---|
| Windows 10/11 | Операционная система |
| Visual Studio 2022 | Разработка приложений |
| .NET 8 SDK | Платформа разработки |
| SQL Server 2022 | База данных для проектов «Обувь» и «Глазки-save» |
| SQL Server Management Studio | Управление SQL Server |
| SQLite | База данных проекта «Цветы» |

---

## 📝 Примечания

- Каждый проект является самостоятельным приложением.
- Проекты используют отдельные базы данных.
- Для демонстрации используются тестовые данные.
- Перед запуском необходимо проверить настройки подключения к базе данных.
- В проекте «Цветы» необходимо заменить `NN` в названии библиотеки на номер пользователя, если это предусмотрено заданием.

---

**Проекты выполнены в рамках производственной практики.**
