# Основы
## Подключение EF Core
- создаем класс контекста данных, который наследуется от `DbContext` и имеет конструктор, принимающий и передающий в базовый конструктор `DbContextOptions`
- создаем строку подключения в `appsettings.json`
- добавляем класс контекста данных в сервисы - `AddDbContext<>()`, сюда передается делегат, принимающий `options` (дальше через этот объект производится настройка)

## Для чего предназначен класс `DbContext`?
- мы создаем класс контекста данных для нашего приложения именно от этого класса
- далее, _экземпляр_ `DbContext` представляет сеанс с базой данных и может использоваться для запроса и сохранения экземпляров сущностей
- _экземпляр_ `DbContext`работает как кеш сущностей, он содержит ссылки на все загруженные сущности, которые могут очень быстро расти в потреблении памяти, а также могут вызывать утечки памяти

## Состояния сущностей (Entity states), что обозначают?
EntityState - это `enum`, который обозначает состояние сущности при отслеживании контекстом.
Название состояния | int | Описание 
-- | -- | --
Detached | 0 | Сущность не отслеживается контекстом.
Unchanged | 1 | Сущность отслеживается контекстом и существует в базе данных. Значения его свойств не изменились по сравнению со значениями в базе данных.
Deleted | 2 | Сущность отслеживается контекстом и существует в базе данных. Он помечен для удаления из базы данных.
Modified | 3 | Сущность отслеживается контекстом и существует в базе данных. Некоторые или все значения его свойств были изменены.
Added | 4 | Сущность отслеживается контекстом, но еще не существует в базе данных.

Вызов `SaveChanges()` по-разному влияет на сущности с разными состояниями:
- Неизмененные сущности не затрагиваются функцией SaveChanges. Обновления не отправляются в базу данных для сущностей в неизмененном состоянии.
- Добавленные сущности вставляются в базу данных, а затем становятся неизменными при возврате `SaveChanges`.
- Измененные сущности обновляются в базе данных, а затем становятся неизменными при возврате `SaveChanges`.
- Удаленные сущности удаляются из базы данных и затем отсоединяются из контекста.

Подробнее: [Change Tracking](https://learn.microsoft.com/en-us/ef/core/change-tracking/), [Accessing Tracked Entities](https://learn.microsoft.com/en-us/ef/core/change-tracking/entity-entries?source=recommendations).

# Создание моделей
<details><summary>Переименование сущностей</summary>

По умолчанию сущности называются по названию свойства `DbSet`, или по названию модели (если добавляется, например, через Fluent API).<br>
Переименование сущности вручную:
- Аннотации данных
    - `[Table("table_name")]`, перед моделью
- Fluent API
    - `ToTable("table_name")`
    ```csharp
    modelBuilder.Entity<User>()
        .ToTable("TABLE_USERS");
    ```
</details>

<details><summary>Добавление схемы в таблицу</summary>

Схема - что-то типо `namespace` для таблиц.<br>
Схемы добавляются только через Fluent API.
- Fluent API
    - `ToTable("table_name", schema: "schema_name")`
    ```csharp
    modelBuilder.Entity<User>()
        .ToTable("TABLE_USERS", schema: "user_store");
    ```
</details>

<details><summary>Переименование столбцов</summary>

Переименование столбцов:
- Аннотации данных
    - `[Column("column_name")]`, перед свойством
- Fluent API
    - `HasColumnName("column_name")`
    ```csharp
    modelBuilder.Entity<User>()
        .Property(u => u.Age)
        .HasColumnName("USER_AGE");
    ```
</details>

###### Первичные ключи
<details><summary>Настройка первичных ключей</summary>

По умолчанию, первичные ключи - это автосвойства с  типом `int`/`GUID` и  именем `Id`/`<modelName>Id`<br><br>
Кастомная настройка внешних ключей:
- Аннотации данных
    - `[Key]` - перед свойством-ключом
- Fluent API
    - `HasKey(x => ...)` - настраивает первичные ключи, составные ключи (создается анонимный тип)
</details>

<details><summary>Настройка имени ключа</summary>

Только Fluent API
- Fluent API
    - `HasKey(x => ...).HasName("name")`
    ```csharp
    modelBuilder.Entity<User>()
        .HasKey(u => u.Indent)
        .HasName("USER_PRIMARY_KEY");
    ```
</details>

<details><summary>Настройка составных ключей</summary>

Только Fluent API
- Fluent API
    - `HasKey(x => ...)` - для создания составного ключа создается анонимный тип
    ```csharp
    modelBuilder.Entity<User>()
        .HasKey(u => new {u.PassportSeria, u.PassportNumber});
    ```
</details>

<details><summary>Настройка альтернативных ключей</summary>

Только Fluent API
- Fluent API
    - `HasAlternateKey(x => ...)`
    ```csharp
    modelBuilder.Entity<User>()
        .HasAlternateKey(u => u.Passport);
    ```
</details>

# Отношения между сущностями
<details><summary>Настройка внешних ключей по умолчанию</summary>

Внешний ключ - это столбец, указывающий на первичный ключ другой сущности.
Для добавления внешних ключей используются:
- навигационное свойство-ссылка (представляет `one`)
- навигационное свойство-коллекция (представляет `many`)
- свойство-внешний ключ (не нужен, если `M:M`)
</details>

<details><summary>Кастомная настройка внешних ключей</summary>

- Атрибуты данных
    - `ForeignKey("fk_name")`, ставится перед свойством-внешним ключом
- Fluent API
    - `HasOne()/WithOne()`
    - `HasMany()/WithMany()`
    - `HasForeignKey()`
    ```csharp
    modelBuilder.Entity<User>
	.HasOne(u => u.Company)
	.WithMany(c => c.Users)
	.HasForeignKey(u => u.CompanyInfoKey);
    ```
</details>

<details><summary>Установка внешнего ключа произвольного свойства</summary>
Альтернативные ключи представляют свойства, которые также, как и первичный ключ, должны иметь уникальное значение, но в то же время они не являются первичными ключами.<br><br>
Добавить можно только через Fluent API:

* `HasPrincipalKey()`
```csharp
modelBuilder.Entity<User>()
	.HasOne(u => u.Company)
	.WithMany(c => c.Users)
	.HasForeignKey(u => u.CompanyName)
	.HasPrincipalKey(c => c.Name);
```
</details>