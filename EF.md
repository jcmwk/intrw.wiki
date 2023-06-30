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
###### Добавление сущности в модель
<details><summary>Добавление модели</summary>

По умолчанию все сущности, для которых определены в классе-контексте `DbSet<modelName>`, включаются в модель и сопоставляются с таблицами в базе данных.<br>
Если включен `nullable`-контекст, то для избавления от предупреждения нужно инициализировать через `null!` или `Set<T>`
```csharp
public DbSet<User> Users { get; set; } = null!;
```

Кастомное добавление сущностей в модель:
- Fluent API
    - `Entity<T>()` - включает в модель сущность `T`
        ```csharp
        modelBuilder.Entity<User>()
        ```
</details>

<details><summary>Исключение сущности из модели</summary>

- Аннотации данных
    - `[NotMapped]` - перед сущностью
- Fluent API
    - `Ignore<T>()` - гарантирует, что `T` не будет добавлена в модель
        ```csharp
        modelBuilder.Ignore<User>()
        ```
</details>

###### Добавление свойств сущности в модель

<details><summary>Добавление/исключение свойств сущностей из модели</summary>

По умолчанию модель включает все свойства сущности, которые определены как:
- публичные
- открыты для записи и чтения
- автосвойства

Удаление свойств сущности из модели:
- Аннотации данных
    - `[NotMapped]` - перед свойством
- Fluent API
    - `Ignore(x => ...)`,
        ```csharp
        modelBuilder.Entity<User>().Ignore(u => u.Adress);
        ```
</details>

###### Добавление полей сущности в модель
<details><summary>Добавление полей сущности в модель</summary>

По умолчанию EF добавляет в модель только свойства сущности, но не поля.

Кастомное добавление полей сущности в модель:
- Fluent API
    - Property("field_name")
        ```csharp
        modelBuilder.Entity<User>()
            .Property("Adress");
        ```
</details>

<details><summary>Добавление свойств (не автосвойств) с ассоциированными полями</summary>

Можно сделать только через Fluent API.

- Fluent API
    - `Property("prop_name").HasField("field_name")
        ```csharp
        modelBuilder.Entity<User>()
            .Property("Adress")
            .HasField("_Adress");
        ```
</details>

###### Переименования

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

###### Обязательные и необязательные свойства

<details><summary>Обязательные свойства</summary>

- Свойство является обязательным, если оно не допускает значение `null`. Если не присвоить обязательным свойствам значение, выйдет ошибка (если на уровне model validation) или исключение (если на уровне базы данных)
- По умолчанию, свойство является необязательным, если оно допускает значение `null`
<br><br>
Кастомная настройка обязательности свойств:
- Аннотации данных
    - `[Required]` - перед свойством
- Fluent API
    - `IsRequired()`
    ```csharp
    modelBuilder.Entity<User>()
        .Property(u => u.Name)
        .IsRequired();
    ```
</details>

###### Значения по умолчанию на уровне БД
<details><summary>Значения по умолчанию</summary>

Для свойств, которые не представляют ключи и для которых не устанавливается значения, используются значения по умолчанию. Например, для свойств типа `int` это значение `0`.
<br><br>
Кастомная настройка значений по умолчанию (только Fluent API):
- Fluent API
    - `HasDefaultValue(value)` - устанавливает значение по умолчанию `value`
    ```csharp
    modelBuilder.Entity<User>()
        .Property(u => u.Age)
        .HasDefaultValue(18);
    ```
    - `HasDefaultValueSql("valueSql")` - устанавливает значение по умолчанию в формате SQL
    ```csharp
    modelBuilder.Entity<User>()
        .Property(u => u.CreatedAd)
        .HasDefaultValueSql("DATETIME('now')");
    ```
</details>

<details><summary>Вычисляемые значения</summary>

Настройка вычисляемых значений свойств (только Fluent API):
- Fluent API
    - `HasComputedColumnSql("compValueSql")` - устанавливает вычисляемое свойство в формате SQL, имеет доступ к столбцам сущности
    ```csharp
    modelBuilder.Entity<User>()
        .Property(u => u.Name)
        .HasComputedColumnSql("FirstName || " " || LastName");
    ```
</details>

###### Ограничения на стороне БД
<details><summary>Ограничения свойств на стороне БД</summary>

- Аннотации данных
    - `[MaxLength(int)]`
- Fluent API
    - `HasCheckConstraint("propName", "constraintSql")` - устанавливает на `propName` ограничение `constraintSql` в формате SQL.<br>
        Опционально: `HasName("name")` - имя для ограничения
        ```csharp
        modelBuilder.Entity<User>()
            .HasCheckConstraint("Age", "Age > 18 AND Age < 100);
        ```
    - `HasMaxLength(int)` - устанавливает для выбранного свойство ограничение в `int` символов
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

###### Индексы

<details><summary>Теория</summary>

Индекс - это структура данных, которая повышает скорость поиска в БД, но за счет дополнительной записи (и соотв. дополнительного использования места на хранителе).
- индекс применяется на столбец
- в операциях поиска может использоваться только один индекс
- индексы могут быть составными - т. е. по нескольким столбцам (тогда важна их позиция)

Некоторые системы управления базами данных позволяют определять **индексы с фильтрами** или **частичные индексы**, которые позволяют выполнять индексацию только по ограниченному набору значений, что увеличивает производительность и уменьшает использование дискового пространства. 
</details>

<details><summary>Добавление индексов</summary>

По умолчанию индекс создается в каждом свойстве (или наборе свойств), используемом в качестве внешнего ключа.<br><br>

Кастомная настройка индексов:
- Аннотации данных
    - `Index("prop_name")` - ставится перед моделью, `prop_name` - свойство для индексирования
- Fluent API
    - `HasIndex(x => ...)`
    ```csharp
    modelBuilder.Entity<User>()
        .HasIndex(u => u.Passport)
    ```
</details>

<details><summary>Добавление составных индексов</summary>

Только Fluent API
- Fluent API
    - `HasIndex(x => ...)` с созданием анонимного типа
    ```csharp
    modelBuilder.Entity<User>()
        .HasIndex(u => new {u.Passport, u.PhoneNumber});
    ```
</details>

<details><summary>Добавление индексов с фильтрами</summary>

Только Fluent API
- Fluent API
    - `HasFilter("sql_filter")`
    ```csharp
    modelBuilder.Entity<User>()
        .HasIndex(u => u.PhoneNumber)
        .HasFilter("[PhoneNumber] IS NOT NULL");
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