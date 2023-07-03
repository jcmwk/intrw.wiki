### Аутентификация и авторизация

<details><summary>Аутентификация на основе JWT</summary>

0. Нужно установить NuGet package - `Microsoft.AspNetCore.Authentication.JwtBearer`<br>
#### Добавление возможности использования токенов
###### 1. Аутентификация добавляется в сервисы в `Program.cs`
```csharp
builder.Services.AddAuthentication(JwtBearerDefaults.AuthenticationScheme)
    .AddJwtBearer(options => 
    {
        options.TokenValidationParameters = new TokenValidationParameters
        {
            ValidateIssuer = true,
            ValidIssuer = "SomeMyAuthServer"
            ValidateAudience = true,
            ValidAudience = "SomeAuthClient"
            ValidateLifetime = true,
            IssuerSigningKey = new SymetricSecurityKey(Encoding.UTF8.GetBytes(config["JwtSettings:Key"])),
            ValidateIssuerSigningKey = true,
         };
    });
```
- Сначала нужно добавить в сервисы аутентификацию и передать туда константу `JwtBearersDefault.AuthenticationScheme`, чтобы указать, что для аутентификации будут использоваться токены: `builder.Service.AddAuthentification(JwtBearersDefault.AuthenticationScheme)`
- С помощью метода `AddJwtBearer()` добавляется конфигурация токена, в аргумент идет делегатная функция, принимающая `options`
    - Параметры валидации токена задаются через свойство `TokenValidationParameters`, в котором создается новый объект `TokenValidationParameters` с различными значениями:<br>
        `bool ValidateIssuer`: указывает, будет ли валидироваться издатель при валидации токена<br>
        `string ValidIssuer`: строка, которая представляет издателя токена<br>
        `bool ValidateAudience`: указывает, будет ли валидироваться потребитель токена<br>
        `string ValidAudience`: строка, которая представляет потребителя токена<br>
        `bool ValidateLifetime`: указывает, будет ли валидироваться время существования<br>
        `SecurityKey IssuerSigningKey`: представляет ключ безопасности - объект `SecurityKey`, который будет применяться при генерации токена<br>
        `bool ValidateIssuerSigningKey`: указывает, будет ли валидироваться ключ безопасности<br>
###### 2. В нужном месте аутентификация и авторизация добавляется как `middleware` в `Program.cs`: `app.UseAuthentication()`; `app.UseAuthorization()`;
#### Генерация токенов
3.

</details>