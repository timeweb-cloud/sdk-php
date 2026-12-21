# OpenAPIClient-php

# Введение
API Timeweb Cloud позволяет вам управлять ресурсами в облаке программным способом с использованием обычных HTTP-запросов.

Множество функций, которые доступны в панели управления Timeweb Cloud, также доступны через API, что позволяет вам автоматизировать ваши собственные сценарии.

В этой документации сперва будет описан общий дизайн и принципы работы API, а после этого конкретные конечные точки. Также будут приведены примеры запросов к ним.


## Запросы
Запросы должны выполняться по протоколу `HTTPS`, чтобы гарантировать шифрование транзакций. Поддерживаются следующие методы запроса:
|Метод|Применение|
|--- |--- |
|GET|Извлекает данные о коллекциях и отдельных ресурсах.|
|POST|Для коллекций создает новый ресурс этого типа. Также используется для выполнения действий с конкретным ресурсом.|
|PUT|Обновляет существующий ресурс.|
|PATCH|Некоторые ресурсы поддерживают частичное обновление, то есть обновление только части атрибутов ресурса, в этом случае вместо метода PUT будет использован PATCH.|
|DELETE|Удаляет ресурс.|

Методы `POST`, `PUT` и `PATCH` могут включать объект в тело запроса с типом содержимого `application/json`.

### Параметры в запросах
Некоторые коллекции поддерживают пагинацию, поиск или сортировку в запросах. В параметрах запроса требуется передать:
- `limit` — обозначает количество записей, которое необходимо вернуть
 - `offset` — указывает на смещение, относительно начала списка
 - `search` — позволяет указать набор символов для поиска
 - `sort` — можно задать правило сортировки коллекции

## Ответы
Запросы вернут один из следующих кодов состояния ответа HTTP:

|Статус|Описание|
|--- |--- |
|200 OK|Действие с ресурсом было выполнено успешно.|
|201 Created|Ресурс был успешно создан. При этом ресурс может быть как уже готовым к использованию, так и находиться в процессе запуска.|
|204 No Content|Действие с ресурсом было выполнено успешно, и ответ не содержит дополнительной информации в теле.|
|400 Bad Request|Был отправлен неверный запрос, например, в нем отсутствуют обязательные параметры и т. д. Тело ответа будет содержать дополнительную информацию об ошибке.|
|401 Unauthorized|Ошибка аутентификации.|
|403 Forbidden|Аутентификация прошла успешно, но недостаточно прав для выполнения действия.|
|404 Not Found|Запрашиваемый ресурс не найден.|
|409 Conflict|Запрос конфликтует с текущим состоянием.|
|423 Locked|Ресурс из запроса заблокирован от применения к нему указанного метода.|
|429 Too Many Requests|Был достигнут лимит по количеству запросов в единицу времени.|
|500 Internal Server Error|При выполнении запроса произошла какая-то внутренняя ошибка. Чтобы решить эту проблему, лучше всего создать тикет в панели управления.|

### Структура успешного ответа
Все конечные точки будут возвращать данные в формате `JSON`. Ответы на `GET`-запросы будут иметь на верхнем уровне следующую структуру атрибутов: 
|Название поля|Тип|Описание|
|--- |--- |--- |
|[entity_name]|object, object[], string[], number[], boolean|Динамическое поле, которое будет меняться в зависимости от запрашиваемого ресурса и будет содержать все атрибуты, необходимые для описания этого ресурса. Например, при запросе списка баз данных будет возвращаться поле `dbs`, а при запросе конкретного облачного сервера `server`. Для некоторых конечных точек в ответе может возвращаться сразу несколько ресурсов.|
|meta|object|Опционально. Объект, который содержит вспомогательную информацию о ресурсе. Чаще всего будет встречаться при запросе коллекций и содержать поле `total`, которое будет указывать на количество элементов в коллекции.|
|response_id|string|Опционально. В большинстве случаев в ответе будет содержаться ID ответа в формате UUIDv4, который однозначно указывает на ваш запрос внутри нашей системы. Если вам потребуется задать вопрос нашей поддержке, приложите к вопросу этот ID— так мы сможем найти ответ на него намного быстрее. Также вы можете использовать этот ID, чтобы убедиться, что это новый ответ на запрос и результат не был получен из кэша.|

Пример запроса на получение списка SSH-ключей:
```
    HTTP/2.0 200 OK
    {
      \"ssh_keys\":[
          {
            \"body\":\"ssh-rsa AAAAB3NzaC1sdfghjkOAsBwWhs= example@device.local\",
            \"created_at\":\"2021-09-15T19:52:27Z\",
            \"expired_at\":null,
            \"id\":5297,
            \"is_default\":false,
            \"name\":\"example@device.local\",
            \"used_at\":null,
            \"used_by\":[]
          }
      ],
      \"meta\":{
          \"total\":1
      },
      \"response_id\":\"94608d15-8672-4eed-8ab6-28bd6fa3cdf7\"
    }
```

### Структура ответа с ошибкой
|Название поля|Тип|Описание|
|--- |--- |--- |
|status_code|number|Короткий числовой идентификатор ошибки.|
|error_code|string|Короткий текстовый идентификатор ошибки, который уточняет числовой идентификатор и удобен для программной обработки. Самый простой пример — это код `not_found` для ошибки 404.|
|message|string, string[]|Опционально. В большинстве случаев в ответе будет содержаться человекочитаемое подробное описание ошибки или ошибок, которые помогут понять, что нужно исправить.|
|response_id|string|Опционально. В большинстве случае в ответе будет содержаться ID ответа в формате UUIDv4, который однозначно указывает на ваш запрос внутри нашей системы. Если вам потребуется задать вопрос нашей поддержке, приложите к вопросу этот ID — так мы сможем найти ответ на него намного быстрее.|

Пример:
```
    HTTP/2.0 403 Forbidden
    {
      \"status_code\": 403,
      \"error_code\":  \"forbidden\",
      \"message\":     \"You do not have access for the attempted action\",
      \"response_id\": \"94608d15-8672-4eed-8ab6-28bd6fa3cdf7\"
    }
```

## Статусы ресурсов
Важно учесть, что при создании большинства ресурсов внутри платформы вам будет сразу возвращен ответ от сервера со статусом `200 OK` или `201 Created` и ID созданного ресурса в теле ответа, но при этом этот ресурс может быть ещё в *состоянии запуска*.

Для того чтобы понять, в каком состоянии сейчас находится ваш ресурс, мы добавили поле `status` в ответ на получение информации о ресурсе.

Список статусов будет отличаться в зависимости от типа ресурса. Увидеть поддерживаемый список статусов вы сможете в описании каждого конкретного ресурса.

 

## Ограничение скорости запросов (Rate Limiting)
Чтобы обеспечить стабильность для всех пользователей, Timeweb Cloud защищает API от всплесков входящего трафика, анализируя количество запросов c каждого аккаунта к каждой конечной точке.

Если ваше приложение отправляет более 20 запросов в секунду на одну конечную точку, то для этого запроса API может вернуть код состояния HTTP `429 Too Many Requests`.


## Аутентификация
Доступ к API осуществляется с помощью JWT-токена. Токенами можно управлять внутри панели управления Timeweb Cloud в разделе *API и Terraform*.

Токен необходимо передавать в заголовке каждого запроса в формате:
```
  Authorization: Bearer $TIMEWEB_CLOUD_TOKEN
```

## Формат примеров API
Примеры в этой документации описаны с помощью `curl`, HTTP-клиента командной строки. На компьютерах `Linux` и `macOS` обычно по умолчанию установлен `curl`, и он доступен для загрузки на всех популярных платформах, включая `Windows`.

Каждый пример разделен на несколько строк символом `\\`, который совместим с `bash`. Типичный пример выглядит так:
```
  curl -X PATCH 
    -H \"Content-Type: application/json\" 
    -H \"Authorization: Bearer $TIMEWEB_CLOUD_TOKEN\" 
    -d '{\"name\":\"Cute Corvus\",\"comment\":\"Development Server\"}' 
    \"https://api.timeweb.cloud/api/v1/dedicated/1051\"
```
- Параметр `-X` задает метод запроса. Для согласованности метод будет указан во всех примерах, даже если он явно не требуется для методов `GET`.
- Строки `-H` задают требуемые HTTP-заголовки.
- Примеры, для которых требуется объект JSON в теле запроса, передают требуемые данные через параметр `-d`.

Чтобы использовать приведенные примеры, не подставляя каждый раз в них свой токен, вы можете добавить токен один раз в переменные окружения в вашей консоли. Например, на `Linux` это можно сделать с помощью команды:

```
TIMEWEB_CLOUD_TOKEN=\"token\"
```

После этого токен будет автоматически подставляться в ваши запросы.

Обратите внимание, что все значения в этой документации являются примерами. Не полагайтесь на IDы операционных систем, тарифов и т.д., используемые в примерах. Используйте соответствующую конечную точку для получения значений перед созданием ресурсов.


## Версионирование
API построено согласно принципам [семантического версионирования](https://semver.org/lang/ru). Это значит, что мы гарантируем обратную совместимость всех изменений в пределах одной мажорной версии.

Мажорная версия каждой конечной точки обозначается в пути запроса, например, запрос `/api/v1/servers` указывает, что этот метод имеет версию 1.


## Installation & Usage

### Requirements

PHP 7.4 and later.
Should also work with PHP 8.0.

### Composer

To install the bindings via [Composer](https://getcomposer.org/), add the following to `composer.json`:

```json
{
  "repositories": [
    {
      "type": "vcs",
      "url": "https://github.com/GIT_USER_ID/GIT_REPO_ID.git"
    }
  ],
  "require": {
    "GIT_USER_ID/GIT_REPO_ID": "*@dev"
  }
}
```

Then run `composer install`

### Manual Installation

Download the files and include `autoload.php`:

```php
<?php
require_once('/path/to/OpenAPIClient-php/vendor/autoload.php');
```

## Getting Started

Please follow the [installation procedure](#installation--usage) and then run the following:

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');



// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\AIAgentIntegrationsApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$create_max_bot = new \OpenAPI\Client\Model\CreateMaxBot(); // \OpenAPI\Client\Model\CreateMaxBot

try {
    $result = $apiInstance->createAgentBotMaxBot($create_max_bot);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling AIAgentIntegrationsApi->createAgentBotMaxBot: ', $e->getMessage(), PHP_EOL;
}

```

## API Endpoints

All URIs are relative to *https://api.timeweb.cloud*

Class | Method | HTTP request | Description
------------ | ------------- | ------------- | -------------
*AIAgentIntegrationsApi* | [**createAgentBotMaxBot**](docs/Api/AIAgentIntegrationsApi.md#createagentbotmaxbot) | **POST** /api/v1/cloud-ai/max-bots | Подключение бота MAX к агенту
*AIAgentIntegrationsApi* | [**createAgentBotTelegramBot**](docs/Api/AIAgentIntegrationsApi.md#createagentbottelegrambot) | **POST** /api/v1/cloud-ai/bots | Подключение Telegram-бота к агенту
*AIAgentIntegrationsApi* | [**createAgentIntegrationCrisp**](docs/Api/AIAgentIntegrationsApi.md#createagentintegrationcrisp) | **POST** /api/v1/cloud-ai/agent/{agent_id}/crisp | Подключение агента к Crisp
*AIAgentIntegrationsApi* | [**createAgentIntegrationJivo**](docs/Api/AIAgentIntegrationsApi.md#createagentintegrationjivo) | **POST** /api/v1/cloud-ai/agent/{agent_id}/jivo | Подключение агента к Jivo
*AIAgentIntegrationsApi* | [**deleteAgentBotMaxBot**](docs/Api/AIAgentIntegrationsApi.md#deleteagentbotmaxbot) | **DELETE** /api/v1/cloud-ai/max-bots/{bot_id} | Отключение бота MAX
*AIAgentIntegrationsApi* | [**deleteAgentBotTelegramBot**](docs/Api/AIAgentIntegrationsApi.md#deleteagentbottelegrambot) | **DELETE** /api/v1/cloud-ai/bots/{bot_id} | Отключение Telegram-бота
*AIAgentIntegrationsApi* | [**deleteAgentIntegrationCrisp**](docs/Api/AIAgentIntegrationsApi.md#deleteagentintegrationcrisp) | **DELETE** /api/v1/cloud-ai/agent/{agent_id}/crisp | Отключение агента от Crisp
*AIAgentIntegrationsApi* | [**deleteAgentIntegrationJivo**](docs/Api/AIAgentIntegrationsApi.md#deleteagentintegrationjivo) | **DELETE** /api/v1/cloud-ai/agent/{agent_id}/jivo | Отключение агента от Jivo
*AIAgentIntegrationsApi* | [**getAgentBotMaxBot**](docs/Api/AIAgentIntegrationsApi.md#getagentbotmaxbot) | **GET** /api/v1/cloud-ai/max-bots/{bot_id} | Получение информации о боте MAX
*AIAgentIntegrationsApi* | [**getAgentBotMaxBots**](docs/Api/AIAgentIntegrationsApi.md#getagentbotmaxbots) | **GET** /api/v1/cloud-ai/max-bots | Получение списка ботов MAX
*AIAgentIntegrationsApi* | [**getAgentBotMaxBotsByAgent**](docs/Api/AIAgentIntegrationsApi.md#getagentbotmaxbotsbyagent) | **GET** /api/v1/cloud-ai/agents/{agent_id}/max-bots | Получение списка ботов MAX агента
*AIAgentIntegrationsApi* | [**getAgentBotTelegramBot**](docs/Api/AIAgentIntegrationsApi.md#getagentbottelegrambot) | **GET** /api/v1/cloud-ai/bots/{bot_id} | Получение информации о Telegram-боте
*AIAgentIntegrationsApi* | [**getAgentBotTelegramBots**](docs/Api/AIAgentIntegrationsApi.md#getagentbottelegrambots) | **GET** /api/v1/cloud-ai/bots | Получение списка Telegram-ботов
*AIAgentIntegrationsApi* | [**getAgentBotTelegramBotsByAgent**](docs/Api/AIAgentIntegrationsApi.md#getagentbottelegrambotsbyagent) | **GET** /api/v1/cloud-ai/agents/{agent_id}/bots | Получение списка Telegram-ботов агента
*AIAgentIntegrationsApi* | [**getAgentIntegrationCrisp**](docs/Api/AIAgentIntegrationsApi.md#getagentintegrationcrisp) | **GET** /api/v1/cloud-ai/agent/{agent_id}/crisp | Получение интеграции агента с Crisp
*AIAgentIntegrationsApi* | [**getAgentIntegrationJivo**](docs/Api/AIAgentIntegrationsApi.md#getagentintegrationjivo) | **GET** /api/v1/cloud-ai/agent/{agent_id}/jivo | Получение интеграции агента с Jivo
*AIAgentIntegrationsApi* | [**updateAgentBotMaxBot**](docs/Api/AIAgentIntegrationsApi.md#updateagentbotmaxbot) | **PATCH** /api/v1/cloud-ai/max-bots/{bot_id} | Изменение бота MAX
*AIAgentIntegrationsApi* | [**updateAgentBotTelegramBot**](docs/Api/AIAgentIntegrationsApi.md#updateagentbottelegrambot) | **PATCH** /api/v1/cloud-ai/bots/{bot_id} | Изменение Telegram-бота
*AIAgentSkillsApi* | [**applyAgentSkillCatalogUpdate**](docs/Api/AIAgentSkillsApi.md#applyagentskillcatalogupdate) | **POST** /api/v1/cloud-ai/skills/{skill_id}/apply-catalog-update | Применение обновления навыка из каталога
*AIAgentSkillsApi* | [**connectAgentSkillsToAgent**](docs/Api/AIAgentSkillsApi.md#connectagentskillstoagent) | **POST** /api/v1/cloud-ai/agents/{agent_id}/skills/connect | Подключение нескольких навыков к агенту
*AIAgentSkillsApi* | [**createAgentSkill**](docs/Api/AIAgentSkillsApi.md#createagentskill) | **POST** /api/v1/cloud-ai/skills | Создание навыка
*AIAgentSkillsApi* | [**deleteAgentSkill**](docs/Api/AIAgentSkillsApi.md#deleteagentskill) | **DELETE** /api/v1/cloud-ai/skills/{skill_id} | Удаление навыка
*AIAgentSkillsApi* | [**disconnectAgentSkillFromAgent**](docs/Api/AIAgentSkillsApi.md#disconnectagentskillfromagent) | **DELETE** /api/v1/cloud-ai/agents/{agent_id}/skills/{skill_id} | Отключение навыка от агента
*AIAgentSkillsApi* | [**duplicateAgentSkill**](docs/Api/AIAgentSkillsApi.md#duplicateagentskill) | **POST** /api/v1/cloud-ai/skills/{skill_id}/duplicate | Копирование навыка
*AIAgentSkillsApi* | [**getAgentSkill**](docs/Api/AIAgentSkillsApi.md#getagentskill) | **GET** /api/v1/cloud-ai/skills/{skill_id} | Получение навыка
*AIAgentSkillsApi* | [**getAgentSkillCatalog**](docs/Api/AIAgentSkillsApi.md#getagentskillcatalog) | **GET** /api/v1/cloud-ai/skill-catalog | Получение каталога навыков
*AIAgentSkillsApi* | [**getAgentSkillLibrary**](docs/Api/AIAgentSkillsApi.md#getagentskilllibrary) | **GET** /api/v1/cloud-ai/skills | Получение списка навыков
*AIAgentSkillsApi* | [**getAgentSkillVersion**](docs/Api/AIAgentSkillsApi.md#getagentskillversion) | **GET** /api/v1/cloud-ai/skills/{skill_id}/versions/{version} | Получение версии навыка
*AIAgentSkillsApi* | [**getAgentSkillVersions**](docs/Api/AIAgentSkillsApi.md#getagentskillversions) | **GET** /api/v1/cloud-ai/skills/{skill_id}/versions | Получение истории версий навыка
*AIAgentSkillsApi* | [**getAgentSkillsForAgent**](docs/Api/AIAgentSkillsApi.md#getagentskillsforagent) | **GET** /api/v1/cloud-ai/agents/{agent_id}/skills | Получение навыков агента
*AIAgentSkillsApi* | [**installAgentSkillFromCatalog**](docs/Api/AIAgentSkillsApi.md#installagentskillfromcatalog) | **POST** /api/v1/cloud-ai/skill-catalog/{catalog_item_id}/install | Установка навыка из каталога
*AIAgentSkillsApi* | [**installAndConnectAgentSkill**](docs/Api/AIAgentSkillsApi.md#installandconnectagentskill) | **POST** /api/v1/cloud-ai/agents/{agent_id}/skills/install-and-connect | Установка навыка из каталога и включение у агента
*AIAgentSkillsApi* | [**rollbackAgentSkillVersion**](docs/Api/AIAgentSkillsApi.md#rollbackagentskillversion) | **POST** /api/v1/cloud-ai/skills/{skill_id}/versions/{version}/rollback | Переключение навыка на версию из истории
*AIAgentSkillsApi* | [**setAgentSkillForAgent**](docs/Api/AIAgentSkillsApi.md#setagentskillforagent) | **PUT** /api/v1/cloud-ai/agents/{agent_id}/skills/{skill_id} | Включение и выключение навыка у агента
*AIAgentSkillsApi* | [**syncAgentSkillAgentsVersions**](docs/Api/AIAgentSkillsApi.md#syncagentskillagentsversions) | **POST** /api/v1/cloud-ai/skills/{skill_id}/agents/sync-versions | Перевод всех агентов навыка на текущую версию
*AIAgentSkillsApi* | [**syncAgentSkillVersionsForAgent**](docs/Api/AIAgentSkillsApi.md#syncagentskillversionsforagent) | **POST** /api/v1/cloud-ai/agents/{agent_id}/skills/sync-versions | Перевод всех навыков агента на текущие версии
*AIAgentSkillsApi* | [**updateAgentSkill**](docs/Api/AIAgentSkillsApi.md#updateagentskill) | **PATCH** /api/v1/cloud-ai/skills/{skill_id} | Изменение навыка
*AIAgentSkillsApi* | [**updateAgentSkillVersionForAgent**](docs/Api/AIAgentSkillsApi.md#updateagentskillversionforagent) | **POST** /api/v1/cloud-ai/agents/{agent_id}/skills/{skill_id}/update-version | Перевод агента на текущую версию навыка
*AIAgentsApi* | [**addAdditionalTokenPackage**](docs/Api/AIAgentsApi.md#addadditionaltokenpackage) | **POST** /api/v1/cloud-ai/agents/{id}/add-additional-token-package | Добавление дополнительного пакета токенов
*AIAgentsApi* | [**changeAgentModel**](docs/Api/AIAgentsApi.md#changeagentmodel) | **PATCH** /api/v1/cloud-ai/agents/{id}/model | Смена модели AI агента
*AIAgentsApi* | [**createAgent**](docs/Api/AIAgentsApi.md#createagent) | **POST** /api/v1/cloud-ai/agents | Создание AI агента
*AIAgentsApi* | [**createAgentEntityLimit**](docs/Api/AIAgentsApi.md#createagententitylimit) | **POST** /api/v1/cloud-ai/agents/{id}/entity-limits | Создание лимита агента
*AIAgentsApi* | [**createAgentV2**](docs/Api/AIAgentsApi.md#createagentv2) | **POST** /api/v2/cloud-ai/agents | Создание AI агента
*AIAgentsApi* | [**deleteAgent**](docs/Api/AIAgentsApi.md#deleteagent) | **DELETE** /api/v1/cloud-ai/agents/{id} | Удаление AI агента
*AIAgentsApi* | [**deleteAgentEntityLimit**](docs/Api/AIAgentsApi.md#deleteagententitylimit) | **DELETE** /api/v1/cloud-ai/agents/{id}/entity-limits/{limit_id} | Удаление лимита агента
*AIAgentsApi* | [**exportAgentChatsCsv**](docs/Api/AIAgentsApi.md#exportagentchatscsv) | **GET** /api/v1/cloud-ai/agents/{id}/chats/docs | Выгрузка чатов агента в CSV
*AIAgentsApi* | [**getAgent**](docs/Api/AIAgentsApi.md#getagent) | **GET** /api/v1/cloud-ai/agents/{id} | Получение AI агента
*AIAgentsApi* | [**getAgentChatList**](docs/Api/AIAgentsApi.md#getagentchatlist) | **GET** /api/v1/cloud-ai/agents/{id}/chat-list | Получение списка чатов агента
*AIAgentsApi* | [**getAgentChatMessages**](docs/Api/AIAgentsApi.md#getagentchatmessages) | **GET** /api/v1/cloud-ai/agents/{id}/chat-list/{chat_id}/messages | Получение сообщений чата агента
*AIAgentsApi* | [**getAgentEntityLimit**](docs/Api/AIAgentsApi.md#getagententitylimit) | **GET** /api/v1/cloud-ai/agents/{id}/entity-limits/{limit_id} | Получение лимита агента
*AIAgentsApi* | [**getAgentEntityLimits**](docs/Api/AIAgentsApi.md#getagententitylimits) | **GET** /api/v1/cloud-ai/agents/{id}/entity-limits | Получение лимитов агента
*AIAgentsApi* | [**getAgentStatistics**](docs/Api/AIAgentsApi.md#getagentstatistics) | **GET** /api/v1/cloud-ai/agents/{id}/statistic | Получение статистики использования токенов агента
*AIAgentsApi* | [**getAgentV3**](docs/Api/AIAgentsApi.md#getagentv3) | **GET** /api/v3/cloud-ai/agents/{id} | Получение AI агента (v3)
*AIAgentsApi* | [**getAgents**](docs/Api/AIAgentsApi.md#getagents) | **GET** /api/v1/cloud-ai/agents | Получение списка AI агентов
*AIAgentsApi* | [**getAgentsV3**](docs/Api/AIAgentsApi.md#getagentsv3) | **GET** /api/v3/cloud-ai/agents | Получение списка AI агентов (v3)
*AIAgentsApi* | [**syncAgentEntityLimits**](docs/Api/AIAgentsApi.md#syncagententitylimits) | **PUT** /api/v1/cloud-ai/agents/{id}/entity-limits/sync | Синхронизация лимитов агента за период
*AIAgentsApi* | [**updateAgent**](docs/Api/AIAgentsApi.md#updateagent) | **PATCH** /api/v1/cloud-ai/agents/{id} | Обновление AI агента
*AIAgentsApi* | [**updateAgentEntityLimit**](docs/Api/AIAgentsApi.md#updateagententitylimit) | **PATCH** /api/v1/cloud-ai/agents/{id}/entity-limits/{limit_id} | Изменение лимита агента
*AIGatewayApi* | [**createAiKey**](docs/Api/AIGatewayApi.md#createaikey) | **POST** /api/v1/cloud-ai/ai-keys | Создание ключа AI Gateway
*AIGatewayApi* | [**createAiKeyLimit**](docs/Api/AIGatewayApi.md#createaikeylimit) | **POST** /api/v1/cloud-ai/ai-keys/{key_id}/entity-limits | Создание лимита ключа AI Gateway
*AIGatewayApi* | [**deleteAiKey**](docs/Api/AIGatewayApi.md#deleteaikey) | **DELETE** /api/v1/cloud-ai/ai-keys/{key_id} | Удаление ключа AI Gateway
*AIGatewayApi* | [**deleteAiKeyLimit**](docs/Api/AIGatewayApi.md#deleteaikeylimit) | **DELETE** /api/v1/cloud-ai/ai-keys/{key_id}/entity-limits/{limit_id} | Удаление лимита ключа AI Gateway
*AIGatewayApi* | [**getAiKeyCallsStatistic**](docs/Api/AIGatewayApi.md#getaikeycallsstatistic) | **GET** /api/v1/cloud-ai/ai-keys/statistic/calls | Получение статистики запросов ключа AI Gateway
*AIGatewayApi* | [**getAiKeyLimit**](docs/Api/AIGatewayApi.md#getaikeylimit) | **GET** /api/v1/cloud-ai/ai-keys/{key_id}/entity-limits/{limit_id} | Получение лимита ключа AI Gateway
*AIGatewayApi* | [**getAiKeyLimits**](docs/Api/AIGatewayApi.md#getaikeylimits) | **GET** /api/v1/cloud-ai/ai-keys/{key_id}/entity-limits | Получение списка лимитов ключа AI Gateway
*AIGatewayApi* | [**getAiKeyModelsStatistic**](docs/Api/AIGatewayApi.md#getaikeymodelsstatistic) | **GET** /api/v1/cloud-ai/ai-keys/statistic/models | Получение списка моделей, использованных ключом AI Gateway
*AIGatewayApi* | [**getAiKeyTokenUsageStatistic**](docs/Api/AIGatewayApi.md#getaikeytokenusagestatistic) | **GET** /api/v1/cloud-ai/ai-keys/statistic/token-usage | Получение статистики расхода токенов ключа AI Gateway
*AIGatewayApi* | [**getAiKeys**](docs/Api/AIGatewayApi.md#getaikeys) | **GET** /api/v1/cloud-ai/ai-keys | Получение списка ключей AI Gateway
*AIGatewayApi* | [**regenerateAiKey**](docs/Api/AIGatewayApi.md#regenerateaikey) | **PUT** /api/v1/cloud-ai/ai-keys/{key_id}/regenerate | Перевыпуск ключа AI Gateway
*AIGatewayApi* | [**syncAiKeyLimits**](docs/Api/AIGatewayApi.md#syncaikeylimits) | **PUT** /api/v1/cloud-ai/ai-keys/{key_id}/entity-limits/sync | Синхронизация лимитов ключа AI Gateway
*AIGatewayApi* | [**updateAiKey**](docs/Api/AIGatewayApi.md#updateaikey) | **PATCH** /api/v1/cloud-ai/ai-keys/{key_id} | Изменение ключа AI Gateway
*AIGatewayApi* | [**updateAiKeyLimit**](docs/Api/AIGatewayApi.md#updateaikeylimit) | **PATCH** /api/v1/cloud-ai/ai-keys/{key_id}/entity-limits/{limit_id} | Изменение лимита ключа AI Gateway
*AIGatewayInferenceApi* | [**cancelAiGatewayBatch**](docs/Api/AIGatewayInferenceApi.md#cancelaigatewaybatch) | **POST** /v1/batches/{batch_id}/cancel | Отмена батча
*AIGatewayInferenceApi* | [**cancelAiGatewayResponse**](docs/Api/AIGatewayInferenceApi.md#cancelaigatewayresponse) | **POST** /v1/responses/{response_id}/cancel | Отмена фонового ответа (Responses API)
*AIGatewayInferenceApi* | [**createAiGatewayBatch**](docs/Api/AIGatewayInferenceApi.md#createaigatewaybatch) | **POST** /v1/batches | Создание батча
*AIGatewayInferenceApi* | [**createAiGatewayChatCompletion**](docs/Api/AIGatewayInferenceApi.md#createaigatewaychatcompletion) | **POST** /v1/chat/completions | Генерация ответа в диалоге (Chat Completions)
*AIGatewayInferenceApi* | [**createAiGatewayCompletion**](docs/Api/AIGatewayInferenceApi.md#createaigatewaycompletion) | **POST** /v1/completions | Продолжение текста (Completions)
*AIGatewayInferenceApi* | [**createAiGatewayEmbedding**](docs/Api/AIGatewayInferenceApi.md#createaigatewayembedding) | **POST** /v1/embeddings | Получение эмбеддингов
*AIGatewayInferenceApi* | [**createAiGatewayImage**](docs/Api/AIGatewayInferenceApi.md#createaigatewayimage) | **POST** /v1/images/generations | Генерация изображений
*AIGatewayInferenceApi* | [**createAiGatewayImageEdit**](docs/Api/AIGatewayInferenceApi.md#createaigatewayimageedit) | **POST** /v1/images/edits | Редактирование изображений
*AIGatewayInferenceApi* | [**createAiGatewayResponse**](docs/Api/AIGatewayInferenceApi.md#createaigatewayresponse) | **POST** /v1/responses | Создание ответа (Responses API)
*AIGatewayInferenceApi* | [**createAiGatewaySpeech**](docs/Api/AIGatewayInferenceApi.md#createaigatewayspeech) | **POST** /v1/audio/speech | Синтез речи
*AIGatewayInferenceApi* | [**createAiGatewayTranscription**](docs/Api/AIGatewayInferenceApi.md#createaigatewaytranscription) | **POST** /v1/audio/transcriptions | Распознавание речи
*AIGatewayInferenceApi* | [**deleteAiGatewayFile**](docs/Api/AIGatewayInferenceApi.md#deleteaigatewayfile) | **DELETE** /v1/files/{file_id} | Удаление файла
*AIGatewayInferenceApi* | [**deleteAiGatewayResponse**](docs/Api/AIGatewayInferenceApi.md#deleteaigatewayresponse) | **DELETE** /v1/responses/{response_id} | Удаление ответа (Responses API)
*AIGatewayInferenceApi* | [**downloadAiGatewayFileContent**](docs/Api/AIGatewayInferenceApi.md#downloadaigatewayfilecontent) | **GET** /v1/files/{file_id}/content | Скачивание файла
*AIGatewayInferenceApi* | [**getAiGatewayBatch**](docs/Api/AIGatewayInferenceApi.md#getaigatewaybatch) | **GET** /v1/batches/{batch_id} | Получение батча
*AIGatewayInferenceApi* | [**getAiGatewayBatches**](docs/Api/AIGatewayInferenceApi.md#getaigatewaybatches) | **GET** /v1/batches | Получение списка батчей
*AIGatewayInferenceApi* | [**getAiGatewayFile**](docs/Api/AIGatewayInferenceApi.md#getaigatewayfile) | **GET** /v1/files/{file_id} | Получение информации о файле
*AIGatewayInferenceApi* | [**getAiGatewayModels**](docs/Api/AIGatewayInferenceApi.md#getaigatewaymodels) | **GET** /v1/models | Получение списка моделей AI Gateway
*AIGatewayInferenceApi* | [**getAiGatewayResponse**](docs/Api/AIGatewayInferenceApi.md#getaigatewayresponse) | **GET** /v1/responses/{response_id} | Получение ответа (Responses API)
*AIGatewayInferenceApi* | [**uploadAiGatewayFile**](docs/Api/AIGatewayInferenceApi.md#uploadaigatewayfile) | **POST** /v1/files | Загрузка файла
*AIModelsApi* | [**getAgentsTokenPackages**](docs/Api/AIModelsApi.md#getagentstokenpackages) | **GET** /api/v1/cloud-ai/token-packages/agents | Получение списка пакетов токенов для агентов
*AIModelsApi* | [**getAiModelParameters**](docs/Api/AIModelsApi.md#getaimodelparameters) | **GET** /api/v3/cloud-ai/model-parameters | Получение справочника характеристик моделей
*AIModelsApi* | [**getAiModelTokenPackages**](docs/Api/AIModelsApi.md#getaimodeltokenpackages) | **GET** /api/v1/cloud-ai/models/{id}/token-packages | Получение пакетов токенов модели
*AIModelsApi* | [**getAiProvider**](docs/Api/AIModelsApi.md#getaiprovider) | **GET** /api/v1/cloud-ai/providers/{id} | Получение провайдера моделей
*AIModelsApi* | [**getAiProviders**](docs/Api/AIModelsApi.md#getaiproviders) | **GET** /api/v1/cloud-ai/providers | Получение списка провайдеров моделей
*AIModelsApi* | [**getKnowledgebasesTokenPackages**](docs/Api/AIModelsApi.md#getknowledgebasestokenpackages) | **GET** /api/v1/cloud-ai/token-packages/knowledge-bases | Получение списка пакетов токенов для баз знаний
*AIModelsApi* | [**getModels**](docs/Api/AIModelsApi.md#getmodels) | **GET** /api/v1/cloud-ai/models | Получение списка моделей (v1)
*AIModelsApi* | [**getModelsV3**](docs/Api/AIModelsApi.md#getmodelsv3) | **GET** /api/v3/cloud-ai/models | Получение списка моделей
*AISolutionsApi* | [**addAiSolutionTelegramBot**](docs/Api/AISolutionsApi.md#addaisolutiontelegrambot) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/telegram/bots | Подключение Telegram-бота к AI-решению
*AISolutionsApi* | [**approveAiSolutionTelegramPairing**](docs/Api/AISolutionsApi.md#approveaisolutiontelegrampairing) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/telegram/bots/{account_key}/pairing/approve | Подтверждение владельца Telegram-бота AI-решения
*AISolutionsApi* | [**createAiSolution**](docs/Api/AISolutionsApi.md#createaisolution) | **POST** /api/v1/cloud-ai/solutions | Создание AI-решения
*AISolutionsApi* | [**deleteAiSolution**](docs/Api/AISolutionsApi.md#deleteaisolution) | **DELETE** /api/v1/cloud-ai/solutions/{solution_id} | Удаление AI-решения
*AISolutionsApi* | [**getAiSolution**](docs/Api/AISolutionsApi.md#getaisolution) | **GET** /api/v1/cloud-ai/solutions/{solution_id} | Получение AI-решения
*AISolutionsApi* | [**getAiSolutionChatFullHistory**](docs/Api/AISolutionsApi.md#getaisolutionchatfullhistory) | **GET** /api/v1/cloud-ai/solutions/{solution_id}/chat/history | Получение всей истории чата AI-решения
*AISolutionsApi* | [**getAiSolutionChatHistory**](docs/Api/AISolutionsApi.md#getaisolutionchathistory) | **GET** /api/v1/cloud-ai/solutions/{solution_id}/chat/conversations/{conversation_id}/messages | Получение истории разговора AI-решения
*AISolutionsApi* | [**getAiSolutionChatStatus**](docs/Api/AISolutionsApi.md#getaisolutionchatstatus) | **GET** /api/v1/cloud-ai/solutions/{solution_id}/chat/status | Получение статуса чата AI-решения
*AISolutionsApi* | [**getAiSolutionMainChatHistory**](docs/Api/AISolutionsApi.md#getaisolutionmainchathistory) | **GET** /api/v1/cloud-ai/solutions/{solution_id}/chat/messages | Получение истории основного разговора AI-решения
*AISolutionsApi* | [**listAiSolutionConversations**](docs/Api/AISolutionsApi.md#listaisolutionconversations) | **GET** /api/v1/cloud-ai/solutions/{solution_id}/chat/conversations | Получение списка разговоров AI-решения
*AISolutionsApi* | [**listAiSolutionTelegramBots**](docs/Api/AISolutionsApi.md#listaisolutiontelegrambots) | **GET** /api/v1/cloud-ai/solutions/{solution_id}/telegram/bots | Получение списка Telegram-ботов AI-решения
*AISolutionsApi* | [**listAiSolutionTypes**](docs/Api/AISolutionsApi.md#listaisolutiontypes) | **GET** /api/v1/cloud-ai/solutions/types | Получение списка типов AI-решений
*AISolutionsApi* | [**listAiSolutions**](docs/Api/AISolutionsApi.md#listaisolutions) | **GET** /api/v1/cloud-ai/solutions | Получение списка AI-решений
*AISolutionsApi* | [**regenerateAiSolutionAiKey**](docs/Api/AISolutionsApi.md#regenerateaisolutionaikey) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/ai-key/regenerate | Перевыпуск ключа AI Gateway решения
*AISolutionsApi* | [**removeAiSolutionTelegramBot**](docs/Api/AISolutionsApi.md#removeaisolutiontelegrambot) | **DELETE** /api/v1/cloud-ai/solutions/{solution_id}/telegram/bots/{account_key} | Отключение Telegram-бота от AI-решения
*AISolutionsApi* | [**resetAiSolutionChat**](docs/Api/AISolutionsApi.md#resetaisolutionchat) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/chat/reset | Сброс контекста разговора AI-решения
*AISolutionsApi* | [**sendAiSolutionMessage**](docs/Api/AISolutionsApi.md#sendaisolutionmessage) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/chat/messages | Отправка сообщения агенту AI-решения
*AISolutionsApi* | [**shutdownAiSolution**](docs/Api/AISolutionsApi.md#shutdownaisolution) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/shutdown | Выключение AI-решения
*AISolutionsApi* | [**startAiSolution**](docs/Api/AISolutionsApi.md#startaisolution) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/start | Запуск AI-решения
*AISolutionsApi* | [**stopAiSolutionChat**](docs/Api/AISolutionsApi.md#stopaisolutionchat) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/chat/stop | Остановка хода агента AI-решения
*AISolutionsApi* | [**streamAiSolutionChat**](docs/Api/AISolutionsApi.md#streamaisolutionchat) | **POST** /api/v1/cloud-ai/solutions/{solution_id}/chat/stream | Отправка сообщения агенту AI-решения с потоковым ответом
*AISolutionsApi* | [**updateAiSolution**](docs/Api/AISolutionsApi.md#updateaisolution) | **PATCH** /api/v1/cloud-ai/solutions/{solution_id} | Изменение AI-решения
*AccountApi* | [**addCountriesToAllowedList**](docs/Api/AccountApi.md#addcountriestoallowedlist) | **POST** /api/v1/auth/access/countries | Добавление стран в список разрешенных
*AccountApi* | [**addIPsToAllowedList**](docs/Api/AccountApi.md#addipstoallowedlist) | **POST** /api/v1/auth/access/ips | Добавление IP-адресов в список разрешенных
*AccountApi* | [**deleteCountriesFromAllowedList**](docs/Api/AccountApi.md#deletecountriesfromallowedlist) | **DELETE** /api/v1/auth/access/countries | Удаление стран из списка разрешенных
*AccountApi* | [**deleteIPsFromAllowedList**](docs/Api/AccountApi.md#deleteipsfromallowedlist) | **DELETE** /api/v1/auth/access/ips | Удаление IP-адресов из списка разрешенных
*AccountApi* | [**getAccountStatus**](docs/Api/AccountApi.md#getaccountstatus) | **GET** /api/v1/account/status | Получение статуса аккаунта
*AccountApi* | [**getAuthAccessSettings**](docs/Api/AccountApi.md#getauthaccesssettings) | **GET** /api/v1/auth/access | Получить информацию о ограничениях авторизации пользователя
*AccountApi* | [**getCountries**](docs/Api/AccountApi.md#getcountries) | **GET** /api/v1/auth/access/countries | Получение списка стран
*AccountApi* | [**getNotificationSettings**](docs/Api/AccountApi.md#getnotificationsettings) | **GET** /api/v1/account/notification-settings | Получение настроек уведомлений аккаунта
*AccountApi* | [**updateAuthRestrictionsByCountries**](docs/Api/AccountApi.md#updateauthrestrictionsbycountries) | **POST** /api/v1/auth/access/countries/enabled | Включение/отключение ограничений по стране
*AccountApi* | [**updateAuthRestrictionsByIP**](docs/Api/AccountApi.md#updateauthrestrictionsbyip) | **POST** /api/v1/auth/access/ips/enabled | Включение/отключение ограничений по IP-адресу
*AccountApi* | [**updateNotificationSettings**](docs/Api/AccountApi.md#updatenotificationsettings) | **PATCH** /api/v1/account/notification-settings | Изменение настроек уведомлений аккаунта
*AppsApi* | [**addProvider**](docs/Api/AppsApi.md#addprovider) | **POST** /api/v1/vcs-provider | Привязка vcs провайдера
*AppsApi* | [**createApp**](docs/Api/AppsApi.md#createapp) | **POST** /api/v1/apps | Создание приложения
*AppsApi* | [**createAppV2**](docs/Api/AppsApi.md#createappv2) | **POST** /api/v2/apps | Создание приложения (v2)
*AppsApi* | [**createDeploy**](docs/Api/AppsApi.md#createdeploy) | **POST** /api/v1/apps/{app_id}/deploy | Запуск деплоя приложения
*AppsApi* | [**deleteApp**](docs/Api/AppsApi.md#deleteapp) | **DELETE** /api/v1/apps/{app_id} | Удаление приложения
*AppsApi* | [**deleteProvider**](docs/Api/AppsApi.md#deleteprovider) | **DELETE** /api/v1/vcs-provider/{provider_id} | Отвязка vcs провайдера от аккаунта
*AppsApi* | [**deployAction**](docs/Api/AppsApi.md#deployaction) | **POST** /api/v1/apps/{app_id}/deploy/{deploy_id}/stop | Остановка деплоя приложения
*AppsApi* | [**getApp**](docs/Api/AppsApi.md#getapp) | **GET** /api/v1/apps/{app_id} | Получение приложения по id
*AppsApi* | [**getAppDeploys**](docs/Api/AppsApi.md#getappdeploys) | **GET** /api/v1/apps/{app_id}/deploys | Получение списка деплоев приложения
*AppsApi* | [**getAppLogs**](docs/Api/AppsApi.md#getapplogs) | **GET** /api/v1/apps/{app_id}/logs | Получение логов приложения
*AppsApi* | [**getAppStatistics**](docs/Api/AppsApi.md#getappstatistics) | **GET** /api/v1/apps/{app_id}/statistics | Получение статистики приложения
*AppsApi* | [**getApps**](docs/Api/AppsApi.md#getapps) | **GET** /api/v1/apps | Получение списка приложений
*AppsApi* | [**getAppsPresets**](docs/Api/AppsApi.md#getappspresets) | **GET** /api/v1/presets/apps | Получение списка доступных тарифов для приложения
*AppsApi* | [**getBranches**](docs/Api/AppsApi.md#getbranches) | **GET** /api/v1/vcs-provider/{provider_id}/repository/{repository_id} | Получение списка веток репозитория
*AppsApi* | [**getCommits**](docs/Api/AppsApi.md#getcommits) | **GET** /api/v1/vcs-provider/{provider_id}/repository/{repository_id}/branch | Получение списка коммитов ветки репозитория
*AppsApi* | [**getDeployLogs**](docs/Api/AppsApi.md#getdeploylogs) | **GET** /api/v1/apps/{app_id}/deploy/{deploy_id}/logs | Получение логов деплоя приложения
*AppsApi* | [**getDeploySettings**](docs/Api/AppsApi.md#getdeploysettings) | **GET** /api/v1/deploy-settings/apps | Получение списка дефолтных настроек деплоя для приложения
*AppsApi* | [**getFrameworks**](docs/Api/AppsApi.md#getframeworks) | **GET** /api/v1/frameworks/apps | Получение списка доступных фреймворков для приложения
*AppsApi* | [**getProviders**](docs/Api/AppsApi.md#getproviders) | **GET** /api/v1/vcs-provider | Получение списка vcs провайдеров
*AppsApi* | [**getRepositories**](docs/Api/AppsApi.md#getrepositories) | **GET** /api/v1/vcs-provider/{provider_id} | Получение списка репозиториев vcs провайдера
*AppsApi* | [**updateAppSettings**](docs/Api/AppsApi.md#updateappsettings) | **PATCH** /api/v1/apps/{app_id} | Изменение настроек приложения
*AppsApi* | [**updateAppState**](docs/Api/AppsApi.md#updateappstate) | **PATCH** /api/v1/apps/{app_id}/action/{action} | Изменение состояния приложения
*BalancersApi* | [**addIPsToBalancer**](docs/Api/BalancersApi.md#addipstobalancer) | **POST** /api/v1/balancers/{balancer_id}/ips | Добавление IP-адресов к балансировщику
*BalancersApi* | [**createBalancer**](docs/Api/BalancersApi.md#createbalancer) | **POST** /api/v1/balancers | Создание бaлансировщика
*BalancersApi* | [**createBalancerRule**](docs/Api/BalancersApi.md#createbalancerrule) | **POST** /api/v1/balancers/{balancer_id}/rules | Создание правила для балансировщика
*BalancersApi* | [**deleteBalancer**](docs/Api/BalancersApi.md#deletebalancer) | **DELETE** /api/v1/balancers/{balancer_id} | Удаление балансировщика
*BalancersApi* | [**deleteBalancerRule**](docs/Api/BalancersApi.md#deletebalancerrule) | **DELETE** /api/v1/balancers/{balancer_id}/rules/{rule_id} | Удаление правила для балансировщика
*BalancersApi* | [**deleteIPsFromBalancer**](docs/Api/BalancersApi.md#deleteipsfrombalancer) | **DELETE** /api/v1/balancers/{balancer_id}/ips | Удаление IP-адресов из балансировщика
*BalancersApi* | [**getBalancer**](docs/Api/BalancersApi.md#getbalancer) | **GET** /api/v1/balancers/{balancer_id} | Получение бaлансировщика
*BalancersApi* | [**getBalancerIPs**](docs/Api/BalancersApi.md#getbalancerips) | **GET** /api/v1/balancers/{balancer_id}/ips | Получение списка IP-адресов балансировщика
*BalancersApi* | [**getBalancerRules**](docs/Api/BalancersApi.md#getbalancerrules) | **GET** /api/v1/balancers/{balancer_id}/rules | Получение правил балансировщика
*BalancersApi* | [**getBalancers**](docs/Api/BalancersApi.md#getbalancers) | **GET** /api/v1/balancers | Получение списка всех бaлансировщиков
*BalancersApi* | [**getBalancersPresets**](docs/Api/BalancersApi.md#getbalancerspresets) | **GET** /api/v1/presets/balancers | Получение списка тарифов для балансировщика
*BalancersApi* | [**updateBalancer**](docs/Api/BalancersApi.md#updatebalancer) | **PATCH** /api/v1/balancers/{balancer_id} | Обновление балансировщика
*BalancersApi* | [**updateBalancerRule**](docs/Api/BalancersApi.md#updatebalancerrule) | **PATCH** /api/v1/balancers/{balancer_id}/rules/{rule_id} | Обновление правила для балансировщика
*CDNApi* | [**addCdnCertificate**](docs/Api/CDNApi.md#addcdncertificate) | **POST** /api/v1/cdn/certificates | Загрузка собственного сертификата CDN
*CDNApi* | [**archiveCdnCertificateTask**](docs/Api/CDNApi.md#archivecdncertificatetask) | **POST** /api/v1/cdn/certificates/tasks/{task_id}/archive | Архивация задачи на выпуск сертификата
*CDNApi* | [**clearCdnResourceCache**](docs/Api/CDNApi.md#clearcdnresourcecache) | **POST** /api/v1/cdn/http-resources/{resource_id}/clear-cache | Очистка кэша CDN-ресурса
*CDNApi* | [**createCdnResource**](docs/Api/CDNApi.md#createcdnresource) | **POST** /api/v1/cdn/http-resources | Создание CDN-ресурса
*CDNApi* | [**deleteCdnCertificate**](docs/Api/CDNApi.md#deletecdncertificate) | **DELETE** /api/v1/cdn/certificates/{certificate_id} | Удаление сертификата CDN
*CDNApi* | [**deleteCdnResource**](docs/Api/CDNApi.md#deletecdnresource) | **DELETE** /api/v1/cdn/http-resources/{resource_id} | Удаление CDN-ресурса
*CDNApi* | [**getCdnCertificateTasks**](docs/Api/CDNApi.md#getcdncertificatetasks) | **GET** /api/v1/cdn/certificates/tasks | Получение списка задач на выпуск сертификатов
*CDNApi* | [**getCdnCertificates**](docs/Api/CDNApi.md#getcdncertificates) | **GET** /api/v1/cdn/certificates | Получение списка сертификатов CDN
*CDNApi* | [**getCdnOriginNodes**](docs/Api/CDNApi.md#getcdnoriginnodes) | **GET** /api/v1/cdn/nodes/origin | Получение списка подсетей узлов CDN
*CDNApi* | [**getCdnPresets**](docs/Api/CDNApi.md#getcdnpresets) | **GET** /api/v1/cdn/presets | Получение списка тарифов CDN
*CDNApi* | [**getCdnResource**](docs/Api/CDNApi.md#getcdnresource) | **GET** /api/v1/cdn/http-resources/{resource_id} | Получение CDN-ресурса
*CDNApi* | [**getCdnResourceConfiguration**](docs/Api/CDNApi.md#getcdnresourceconfiguration) | **GET** /api/v1/cdn/http-resources/{resource_id}/configuration | Получение конфигурации CDN-ресурса
*CDNApi* | [**getCdnResourceNodes**](docs/Api/CDNApi.md#getcdnresourcenodes) | **GET** /api/v1/cdn/nodes/http-resources/{resource_id} | Получение списка раздающих узлов CDN-ресурса
*CDNApi* | [**getCdnResourceStatistics**](docs/Api/CDNApi.md#getcdnresourcestatistics) | **GET** /api/v1/cdn/http-resources/{resource_id}/statistics | Получение статистики CDN-ресурса
*CDNApi* | [**getCdnResources**](docs/Api/CDNApi.md#getcdnresources) | **GET** /api/v1/cdn/http-resources | Получение списка CDN-ресурсов
*CDNApi* | [**issueCdnCertificate**](docs/Api/CDNApi.md#issuecdncertificate) | **POST** /api/v1/cdn/certificates/issue | Выпуск сертификата Let&#39;s Encrypt для CDN-ресурса
*CDNApi* | [**preloadCdnResourceCache**](docs/Api/CDNApi.md#preloadcdnresourcecache) | **POST** /api/v1/cdn/http-resources/{resource_id}/preload-cache | Предварительная загрузка кэша CDN-ресурса
*CDNApi* | [**resumeCdnResource**](docs/Api/CDNApi.md#resumecdnresource) | **POST** /api/v1/cdn/http-resources/{resource_id}/resume | Возобновление раздачи CDN-ресурса
*CDNApi* | [**suspendCdnResource**](docs/Api/CDNApi.md#suspendcdnresource) | **POST** /api/v1/cdn/http-resources/{resource_id}/suspend | Приостановка раздачи CDN-ресурса
*CDNApi* | [**updateCdnResource**](docs/Api/CDNApi.md#updatecdnresource) | **PATCH** /api/v1/cdn/http-resources/{resource_id} | Изменение CDN-ресурса
*ContainerRegistryApi* | [**createRegistry**](docs/Api/ContainerRegistryApi.md#createregistry) | **POST** /api/v1/container-registry | Создание реестра
*ContainerRegistryApi* | [**deleteRegistry**](docs/Api/ContainerRegistryApi.md#deleteregistry) | **DELETE** /api/v1/container-registry/{registry_id} | Удаление реестра
*ContainerRegistryApi* | [**getRegistries**](docs/Api/ContainerRegistryApi.md#getregistries) | **GET** /api/v1/container-registry | Получение списка реестров контейнеров
*ContainerRegistryApi* | [**getRegistry**](docs/Api/ContainerRegistryApi.md#getregistry) | **GET** /api/v1/container-registry/{registry_id} | Получение информации о реестре
*ContainerRegistryApi* | [**getRegistryGcScanReport**](docs/Api/ContainerRegistryApi.md#getregistrygcscanreport) | **GET** /api/v1/container-registry/{registry_id}/gc-scans/{scan_id}/report | Скачивание текстового отчёта сканирования реестра
*ContainerRegistryApi* | [**getRegistryGcScans**](docs/Api/ContainerRegistryApi.md#getregistrygcscans) | **GET** /api/v1/container-registry/{registry_id}/gc-scans | Получение истории сканирований реестра
*ContainerRegistryApi* | [**getRegistryPresets**](docs/Api/ContainerRegistryApi.md#getregistrypresets) | **GET** /api/v1/container-registry/presets | Получение списка тарифов
*ContainerRegistryApi* | [**getRegistryRepositories**](docs/Api/ContainerRegistryApi.md#getregistryrepositories) | **GET** /api/v1/container-registry/{registry_id}/repositories | Получение списка репозиториев
*ContainerRegistryApi* | [**getRegistryRepositoriesTags**](docs/Api/ContainerRegistryApi.md#getregistryrepositoriestags) | **GET** /api/v1/container-registry/{registry_id}/repositories/tags | Получение списка репозиториев и их тегов
*ContainerRegistryApi* | [**getRegistryRetentionRules**](docs/Api/ContainerRegistryApi.md#getregistryretentionrules) | **GET** /api/v1/container-registry/{registry_id}/retention-rules | Получение правил политики удаления образов
*ContainerRegistryApi* | [**startRegistryGcScan**](docs/Api/ContainerRegistryApi.md#startregistrygcscan) | **POST** /api/v1/container-registry/{registry_id}/gc-scans | Запуск ручного сканирования реестра
*ContainerRegistryApi* | [**updateRegistry**](docs/Api/ContainerRegistryApi.md#updateregistry) | **PATCH** /api/v1/container-registry/{registry_id} | Обновление информации о реестре
*ContainerRegistryApi* | [**updateRegistryRetentionRules**](docs/Api/ContainerRegistryApi.md#updateregistryretentionrules) | **PUT** /api/v1/container-registry/{registry_id}/retention-rules | Сохранение правил политики удаления образов
*DatabasesApi* | [**createDatabaseBackup**](docs/Api/DatabasesApi.md#createdatabasebackup) | **POST** /api/v1/dbs/{db_id}/backups | Создание бэкапа базы данных
*DatabasesApi* | [**createDatabaseBackupDownloadUrl**](docs/Api/DatabasesApi.md#createdatabasebackupdownloadurl) | **POST** /api/v1/dbs/{db_id}/backups/{backup_id}/download-url | Получение ссылки для скачивания бэкапа базы данных
*DatabasesApi* | [**createDatabaseCluster**](docs/Api/DatabasesApi.md#createdatabasecluster) | **POST** /api/v1/databases | Создание кластера базы данных
*DatabasesApi* | [**createDatabaseInstance**](docs/Api/DatabasesApi.md#createdatabaseinstance) | **POST** /api/v1/databases/{db_cluster_id}/instances | Создание инстанса базы данных
*DatabasesApi* | [**createDatabaseS3Backup**](docs/Api/DatabasesApi.md#createdatabases3backup) | **POST** /api/v2/databases/{db_id}/backups | Создание S3-бэкапа базы данных
*DatabasesApi* | [**createDatabaseUser**](docs/Api/DatabasesApi.md#createdatabaseuser) | **POST** /api/v1/databases/{db_cluster_id}/admins | Создание пользователя базы данных
*DatabasesApi* | [**deleteDatabaseBackup**](docs/Api/DatabasesApi.md#deletedatabasebackup) | **DELETE** /api/v1/dbs/{db_id}/backups/{backup_id} | Удаление бэкапа базы данных
*DatabasesApi* | [**deleteDatabaseCluster**](docs/Api/DatabasesApi.md#deletedatabasecluster) | **DELETE** /api/v1/databases/{db_cluster_id} | Удаление кластера базы данных
*DatabasesApi* | [**deleteDatabaseInstance**](docs/Api/DatabasesApi.md#deletedatabaseinstance) | **DELETE** /api/v1/databases/{db_cluster_id}/instances/{instance_id} | Удаление инстанса базы данных
*DatabasesApi* | [**deleteDatabaseS3Backup**](docs/Api/DatabasesApi.md#deletedatabases3backup) | **DELETE** /api/v2/databases/{db_id}/backups/{backup_id} | Удаление S3-бэкапа базы данных
*DatabasesApi* | [**deleteDatabaseUser**](docs/Api/DatabasesApi.md#deletedatabaseuser) | **DELETE** /api/v1/databases/{db_cluster_id}/admins/{admin_id} | Удаление пользователя базы данных
*DatabasesApi* | [**getDatabaseAutoBackupsSettings**](docs/Api/DatabasesApi.md#getdatabaseautobackupssettings) | **GET** /api/v1/dbs/{db_id}/auto-backups | Получение настроек автобэкапов базы данных
*DatabasesApi* | [**getDatabaseBackup**](docs/Api/DatabasesApi.md#getdatabasebackup) | **GET** /api/v1/dbs/{db_id}/backups/{backup_id} | Получение бэкапа базы данных
*DatabasesApi* | [**getDatabaseBackups**](docs/Api/DatabasesApi.md#getdatabasebackups) | **GET** /api/v1/dbs/{db_id}/backups | Список бэкапов базы данных
*DatabasesApi* | [**getDatabaseCluster**](docs/Api/DatabasesApi.md#getdatabasecluster) | **GET** /api/v1/databases/{db_cluster_id} | Получение кластера базы данных
*DatabasesApi* | [**getDatabaseClusterReplicas**](docs/Api/DatabasesApi.md#getdatabaseclusterreplicas) | **GET** /api/v1/databases/{db_cluster_id}/replicas | Получение списка реплик кластера базы данных
*DatabasesApi* | [**getDatabaseClusterTypes**](docs/Api/DatabasesApi.md#getdatabaseclustertypes) | **GET** /api/v1/database-types | Получение списка типов кластеров баз данных
*DatabasesApi* | [**getDatabaseClusters**](docs/Api/DatabasesApi.md#getdatabaseclusters) | **GET** /api/v1/databases | Получение списка кластеров баз данных
*DatabasesApi* | [**getDatabaseConfigurators**](docs/Api/DatabasesApi.md#getdatabaseconfigurators) | **GET** /api/v1/configurator/databases | Получение списка конфигураторов баз данных
*DatabasesApi* | [**getDatabaseDefaultParameters**](docs/Api/DatabasesApi.md#getdatabasedefaultparameters) | **GET** /api/v1/dbs/default-parameters | Получение рекомендуемых значений параметров баз данных
*DatabasesApi* | [**getDatabaseInstance**](docs/Api/DatabasesApi.md#getdatabaseinstance) | **GET** /api/v1/databases/{db_cluster_id}/instances/{instance_id} | Получение инстанса базы данных
*DatabasesApi* | [**getDatabaseInstances**](docs/Api/DatabasesApi.md#getdatabaseinstances) | **GET** /api/v1/databases/{db_cluster_id}/instances | Получение списка инстансов баз данных
*DatabasesApi* | [**getDatabaseParameters**](docs/Api/DatabasesApi.md#getdatabaseparameters) | **GET** /api/v1/dbs/parameters | Получение списка параметров баз данных
*DatabasesApi* | [**getDatabasePreset**](docs/Api/DatabasesApi.md#getdatabasepreset) | **GET** /api/v2/dbs/presets/{preset_id} | Получение тарифа для базы данных
*DatabasesApi* | [**getDatabasePrivileges**](docs/Api/DatabasesApi.md#getdatabaseprivileges) | **GET** /api/v1/databases/{db_cluster_id}/privileges | Получение привилегий кластера базы данных
*DatabasesApi* | [**getDatabaseS3Backup**](docs/Api/DatabasesApi.md#getdatabases3backup) | **GET** /api/v2/databases/{db_id}/backups/{backup_id} | Получение S3-бэкапа базы данных
*DatabasesApi* | [**getDatabaseS3Backups**](docs/Api/DatabasesApi.md#getdatabases3backups) | **GET** /api/v2/databases/{db_id}/backups | Список S3-бэкапов базы данных
*DatabasesApi* | [**getDatabaseUser**](docs/Api/DatabasesApi.md#getdatabaseuser) | **GET** /api/v1/databases/{db_cluster_id}/admins/{admin_id} | Получение пользователя базы данных
*DatabasesApi* | [**getDatabaseUsers**](docs/Api/DatabasesApi.md#getdatabaseusers) | **GET** /api/v1/databases/{db_cluster_id}/admins | Получение списка пользователей базы данных
*DatabasesApi* | [**getDatabasesPresets**](docs/Api/DatabasesApi.md#getdatabasespresets) | **GET** /api/v2/presets/dbs | Получение списка тарифов для баз данных
*DatabasesApi* | [**performDatabaseClusterAction**](docs/Api/DatabasesApi.md#performdatabaseclusteraction) | **POST** /api/v1/databases/{db_cluster_id}/action | Выполнение действия над кластером базы данных
*DatabasesApi* | [**restoreDatabaseFromBackup**](docs/Api/DatabasesApi.md#restoredatabasefrombackup) | **PUT** /api/v1/dbs/{db_id}/backups/{backup_id} | Восстановление базы данных из бэкапа
*DatabasesApi* | [**updateDatabaseAutoBackupsSettings**](docs/Api/DatabasesApi.md#updatedatabaseautobackupssettings) | **PATCH** /api/v1/dbs/{db_id}/auto-backups | Изменение настроек автобэкапов базы данных
*DatabasesApi* | [**updateDatabaseBackup**](docs/Api/DatabasesApi.md#updatedatabasebackup) | **PATCH** /api/v1/dbs/{db_id}/backups/{backup_id} | Изменение комментария к бэкапу базы данных
*DatabasesApi* | [**updateDatabaseCluster**](docs/Api/DatabasesApi.md#updatedatabasecluster) | **PATCH** /api/v1/databases/{db_cluster_id} | Изменение кластера базы данных
*DatabasesApi* | [**updateDatabaseClusterV2**](docs/Api/DatabasesApi.md#updatedatabaseclusterv2) | **PATCH** /api/v2/databases/{db_cluster_id} | Изменение кластера базы данных (v2)
*DatabasesApi* | [**updateDatabaseInstance**](docs/Api/DatabasesApi.md#updatedatabaseinstance) | **PATCH** /api/v1/databases/{db_cluster_id}/instances/{instance_id} | Изменение инстанса базы данных
*DatabasesApi* | [**updateDatabaseS3Backup**](docs/Api/DatabasesApi.md#updatedatabases3backup) | **PATCH** /api/v2/databases/{db_id}/backups/{backup_id} | Изменение комментария S3-бэкапа базы данных
*DatabasesApi* | [**updateDatabaseUser**](docs/Api/DatabasesApi.md#updatedatabaseuser) | **PATCH** /api/v1/databases/{db_cluster_id}/admins/{admin_id} | Изменение пользователя базы данных
*DedicatedServersApi* | [**createDedicatedServer**](docs/Api/DedicatedServersApi.md#creatededicatedserver) | **POST** /api/v1/dedicated-servers | Создание выделенного сервера
*DedicatedServersApi* | [**deleteDedicatedServer**](docs/Api/DedicatedServersApi.md#deletededicatedserver) | **DELETE** /api/v1/dedicated-servers/{dedicated_id} | Удаление выделенного сервера
*DedicatedServersApi* | [**getDedicatedServer**](docs/Api/DedicatedServersApi.md#getdedicatedserver) | **GET** /api/v1/dedicated-servers/{dedicated_id} | Получение выделенного сервера
*DedicatedServersApi* | [**getDedicatedServerPresetAdditionalServices**](docs/Api/DedicatedServersApi.md#getdedicatedserverpresetadditionalservices) | **GET** /api/v1/presets/dedicated-servers/{preset_id}/additional-services | Получение дополнительных услуг для выделенного сервера
*DedicatedServersApi* | [**getDedicatedServers**](docs/Api/DedicatedServersApi.md#getdedicatedservers) | **GET** /api/v1/dedicated-servers | Получение списка выделенных серверов
*DedicatedServersApi* | [**getDedicatedServersPresets**](docs/Api/DedicatedServersApi.md#getdedicatedserverspresets) | **GET** /api/v1/presets/dedicated-servers | Получение списка тарифов для выделенного сервера
*DedicatedServersApi* | [**updateDedicatedServer**](docs/Api/DedicatedServersApi.md#updatededicatedserver) | **PATCH** /api/v1/dedicated-servers/{dedicated_id} | Обновление выделенного сервера
*DomainsApi* | [**addDomain**](docs/Api/DomainsApi.md#adddomain) | **POST** /api/v1/add-domain/{fqdn} | Добавление домена на аккаунт
*DomainsApi* | [**addSubdomain**](docs/Api/DomainsApi.md#addsubdomain) | **POST** /api/v1/domains/{fqdn}/subdomains/{subdomain} | Добавление поддомена
*DomainsApi* | [**checkDomain**](docs/Api/DomainsApi.md#checkdomain) | **GET** /api/v1/check-domain/{fqdn} | Проверить, доступен ли домен для регистрации
*DomainsApi* | [**createDomainDNSRecord**](docs/Api/DomainsApi.md#createdomaindnsrecord) | **POST** /api/v1/domains/{fqdn}/dns-records | Добавить информацию о DNS-записи для домена или поддомена
*DomainsApi* | [**createDomainDNSRecordV2**](docs/Api/DomainsApi.md#createdomaindnsrecordv2) | **POST** /api/v2/domains/{fqdn}/dns-records | Добавить информацию о DNS-записи для домена или поддомена
*DomainsApi* | [**createDomainRequest**](docs/Api/DomainsApi.md#createdomainrequest) | **POST** /api/v1/domains-requests | Создание заявки на регистрацию/продление/трансфер домена
*DomainsApi* | [**createPerson**](docs/Api/DomainsApi.md#createperson) | **POST** /api/v1/persons | Создание администратора доменов
*DomainsApi* | [**deleteDomain**](docs/Api/DomainsApi.md#deletedomain) | **DELETE** /api/v1/domains/{fqdn} | Удаление домена
*DomainsApi* | [**deleteDomainDNSRecord**](docs/Api/DomainsApi.md#deletedomaindnsrecord) | **DELETE** /api/v1/domains/{fqdn}/dns-records/{record_id} | Удалить информацию о DNS-записи для домена или поддомена
*DomainsApi* | [**deleteDomainDNSRecordV2**](docs/Api/DomainsApi.md#deletedomaindnsrecordv2) | **DELETE** /api/v2/domains/{fqdn}/dns-records/{record_id} | Удалить информацию о DNS-записи для домена или поддомена
*DomainsApi* | [**deletePerson**](docs/Api/DomainsApi.md#deleteperson) | **DELETE** /api/v1/persons/{person_id} | Удаление администратора доменов
*DomainsApi* | [**deleteSubdomain**](docs/Api/DomainsApi.md#deletesubdomain) | **DELETE** /api/v1/domains/{fqdn}/subdomains/{subdomain} | Удаление поддомена
*DomainsApi* | [**getDomain**](docs/Api/DomainsApi.md#getdomain) | **GET** /api/v1/domains/{fqdn} | Получение информации о домене
*DomainsApi* | [**getDomainDNSRecords**](docs/Api/DomainsApi.md#getdomaindnsrecords) | **GET** /api/v1/domains/{fqdn}/dns-records | Получить информацию обо всех пользовательских DNS-записях домена или поддомена
*DomainsApi* | [**getDomainDNSRecordsV2**](docs/Api/DomainsApi.md#getdomaindnsrecordsv2) | **GET** /api/v2/domains/{fqdn}/dns-records | Получить информацию обо всех пользовательских DNS-записях домена или поддомена
*DomainsApi* | [**getDomainDefaultDNSRecords**](docs/Api/DomainsApi.md#getdomaindefaultdnsrecords) | **GET** /api/v1/domains/{fqdn}/default-dns-records | Получить информацию обо всех DNS-записях по умолчанию домена или поддомена
*DomainsApi* | [**getDomainNameServers**](docs/Api/DomainsApi.md#getdomainnameservers) | **GET** /api/v1/domains/{fqdn}/name-servers | Получение списка name-серверов домена
*DomainsApi* | [**getDomainRequest**](docs/Api/DomainsApi.md#getdomainrequest) | **GET** /api/v1/domains-requests/{request_id} | Получение заявки на регистрацию/продление/трансфер домена
*DomainsApi* | [**getDomainRequests**](docs/Api/DomainsApi.md#getdomainrequests) | **GET** /api/v1/domains-requests | Получение списка заявок на регистрацию/продление/трансфер домена
*DomainsApi* | [**getDomains**](docs/Api/DomainsApi.md#getdomains) | **GET** /api/v1/domains | Получение списка всех доменов
*DomainsApi* | [**getPerson**](docs/Api/DomainsApi.md#getperson) | **GET** /api/v1/persons/{person_id} | Получение администратора доменов
*DomainsApi* | [**getPersons**](docs/Api/DomainsApi.md#getpersons) | **GET** /api/v1/persons | Получение списка администраторов доменов
*DomainsApi* | [**getTLD**](docs/Api/DomainsApi.md#gettld) | **GET** /api/v1/tlds/{tld_id} | Получить информацию о доменной зоне по ID
*DomainsApi* | [**getTLDs**](docs/Api/DomainsApi.md#gettlds) | **GET** /api/v1/tlds | Получить информацию о доменных зонах
*DomainsApi* | [**updateDomainAutoProlongation**](docs/Api/DomainsApi.md#updatedomainautoprolongation) | **PATCH** /api/v1/domains/{fqdn} | Включение/выключение автопродления домена
*DomainsApi* | [**updateDomainDNSRecord**](docs/Api/DomainsApi.md#updatedomaindnsrecord) | **PATCH** /api/v1/domains/{fqdn}/dns-records/{record_id} | Обновить информацию о DNS-записи домена или поддомена
*DomainsApi* | [**updateDomainDNSRecordV2**](docs/Api/DomainsApi.md#updatedomaindnsrecordv2) | **PATCH** /api/v2/domains/{fqdn}/dns-records/{record_id} | Обновить информацию о DNS-записи домена или поддомена
*DomainsApi* | [**updateDomainNameServers**](docs/Api/DomainsApi.md#updatedomainnameservers) | **PUT** /api/v1/domains/{fqdn}/name-servers | Изменение name-серверов домена
*DomainsApi* | [**updateDomainRequest**](docs/Api/DomainsApi.md#updatedomainrequest) | **PATCH** /api/v1/domains-requests/{request_id} | Оплата/обновление заявки на регистрацию/продление/трансфер домена
*DomainsApi* | [**updatePerson**](docs/Api/DomainsApi.md#updateperson) | **PUT** /api/v1/persons/{person_id} | Обновление контактных данных администратора доменов
*FirewallApi* | [**addResourceToGroup**](docs/Api/FirewallApi.md#addresourcetogroup) | **POST** /api/v1/firewall/groups/{group_id}/resources/{resource_id} | Линковка ресурса в firewall group
*FirewallApi* | [**createGroup**](docs/Api/FirewallApi.md#creategroup) | **POST** /api/v1/firewall/groups | Создание группы правил
*FirewallApi* | [**createGroupRule**](docs/Api/FirewallApi.md#creategrouprule) | **POST** /api/v1/firewall/groups/{group_id}/rules | Создание firewall правила
*FirewallApi* | [**deleteGroup**](docs/Api/FirewallApi.md#deletegroup) | **DELETE** /api/v1/firewall/groups/{group_id} | Удаление группы правил
*FirewallApi* | [**deleteGroupRule**](docs/Api/FirewallApi.md#deletegrouprule) | **DELETE** /api/v1/firewall/groups/{group_id}/rules/{rule_id} | Удаление firewall правила
*FirewallApi* | [**deleteResourceFromGroup**](docs/Api/FirewallApi.md#deleteresourcefromgroup) | **DELETE** /api/v1/firewall/groups/{group_id}/resources/{resource_id} | Отлинковка ресурса из firewall group
*FirewallApi* | [**getGroup**](docs/Api/FirewallApi.md#getgroup) | **GET** /api/v1/firewall/groups/{group_id} | Получение информации о группе правил
*FirewallApi* | [**getGroupResources**](docs/Api/FirewallApi.md#getgroupresources) | **GET** /api/v1/firewall/groups/{group_id}/resources | Получение слинкованных ресурсов
*FirewallApi* | [**getGroupRule**](docs/Api/FirewallApi.md#getgrouprule) | **GET** /api/v1/firewall/groups/{group_id}/rules/{rule_id} | Получение информации о правиле
*FirewallApi* | [**getGroupRules**](docs/Api/FirewallApi.md#getgrouprules) | **GET** /api/v1/firewall/groups/{group_id}/rules | Получение списка правил
*FirewallApi* | [**getGroups**](docs/Api/FirewallApi.md#getgroups) | **GET** /api/v1/firewall/groups | Получение групп правил
*FirewallApi* | [**getRulesForResource**](docs/Api/FirewallApi.md#getrulesforresource) | **GET** /api/v1/firewall/service/{resource_type}/{resource_id} | Получение групп правил для ресурса
*FirewallApi* | [**updateGroup**](docs/Api/FirewallApi.md#updategroup) | **PATCH** /api/v1/firewall/groups/{group_id} | Обновление группы правил
*FirewallApi* | [**updateGroupRule**](docs/Api/FirewallApi.md#updategrouprule) | **PATCH** /api/v1/firewall/groups/{group_id}/rules/{rule_id} | Обновление firewall правила
*FloatingIPApi* | [**bindFloatingIp**](docs/Api/FloatingIPApi.md#bindfloatingip) | **POST** /api/v1/floating-ips/{floating_ip_id}/bind | Привязать IP к сервису
*FloatingIPApi* | [**createFloatingIp**](docs/Api/FloatingIPApi.md#createfloatingip) | **POST** /api/v1/floating-ips | Создание плавающего IP
*FloatingIPApi* | [**deleteFloatingIP**](docs/Api/FloatingIPApi.md#deletefloatingip) | **DELETE** /api/v1/floating-ips/{floating_ip_id} | Удаление плавающего IP по ID
*FloatingIPApi* | [**getFloatingIp**](docs/Api/FloatingIPApi.md#getfloatingip) | **GET** /api/v1/floating-ips/{floating_ip_id} | Получение плавающего IP
*FloatingIPApi* | [**getFloatingIps**](docs/Api/FloatingIPApi.md#getfloatingips) | **GET** /api/v1/floating-ips | Получение списка плавающих IP
*FloatingIPApi* | [**unbindFloatingIp**](docs/Api/FloatingIPApi.md#unbindfloatingip) | **POST** /api/v1/floating-ips/{floating_ip_id}/unbind | Отвязать IP от сервиса
*FloatingIPApi* | [**updateFloatingIP**](docs/Api/FloatingIPApi.md#updatefloatingip) | **PATCH** /api/v1/floating-ips/{floating_ip_id} | Изменение плавающего IP по ID
*ImagesApi* | [**createImage**](docs/Api/ImagesApi.md#createimage) | **POST** /api/v1/images | Создание образа
*ImagesApi* | [**createImageDownloadUrl**](docs/Api/ImagesApi.md#createimagedownloadurl) | **POST** /api/v1/images/{image_id}/download-url | Создание ссылки на скачивание образа
*ImagesApi* | [**deleteImage**](docs/Api/ImagesApi.md#deleteimage) | **DELETE** /api/v1/images/{image_id} | Удаление образа
*ImagesApi* | [**deleteImageDownloadURL**](docs/Api/ImagesApi.md#deleteimagedownloadurl) | **DELETE** /api/v1/images/{image_id}/download-url/{image_url_id} | Удаление ссылки на образ
*ImagesApi* | [**getImage**](docs/Api/ImagesApi.md#getimage) | **GET** /api/v1/images/{image_id} | Получение информации о образе
*ImagesApi* | [**getImageDownloadURL**](docs/Api/ImagesApi.md#getimagedownloadurl) | **GET** /api/v1/images/{image_id}/download-url/{image_url_id} | Получение информации о ссылке на скачивание образа
*ImagesApi* | [**getImageDownloadURLs**](docs/Api/ImagesApi.md#getimagedownloadurls) | **GET** /api/v1/images/{image_id}/download-url | Получение информации о ссылках на скачивание образов
*ImagesApi* | [**getImageUploadUrl**](docs/Api/ImagesApi.md#getimageuploadurl) | **GET** /api/v1/images/{image_id}/upload-url | Получение ссылки на загрузку образа
*ImagesApi* | [**getImages**](docs/Api/ImagesApi.md#getimages) | **GET** /api/v1/images | Получение списка образов
*ImagesApi* | [**updateImage**](docs/Api/ImagesApi.md#updateimage) | **PATCH** /api/v1/images/{image_id} | Обновление информации о образе
*ImagesApi* | [**uploadImage**](docs/Api/ImagesApi.md#uploadimage) | **POST** /api/v1/images/{image_id} | Загрузка образа
*KnowledgeBasesApi* | [**addAdditionalTokenPackageToKnowledgebase**](docs/Api/KnowledgeBasesApi.md#addadditionaltokenpackagetoknowledgebase) | **POST** /api/v1/cloud-ai/knowledge-bases/{id}/add-additional-token-package | Покупка дополнительных пакетов токенов
*KnowledgeBasesApi* | [**createKnowledgebase**](docs/Api/KnowledgeBasesApi.md#createknowledgebase) | **POST** /api/v1/cloud-ai/knowledge-bases | Создание базы знаний
*KnowledgeBasesApi* | [**createKnowledgebaseDocument**](docs/Api/KnowledgeBasesApi.md#createknowledgebasedocument) | **POST** /api/v1/cloud-ai/knowledge-bases/{id}/documents | Добавление документа по ссылке
*KnowledgeBasesApi* | [**deleteDocument**](docs/Api/KnowledgeBasesApi.md#deletedocument) | **DELETE** /api/v1/cloud-ai/knowledge-bases/{id}/documents/{document_id} | Удаление документа из базы знаний
*KnowledgeBasesApi* | [**deleteKnowledgebase**](docs/Api/KnowledgeBasesApi.md#deleteknowledgebase) | **DELETE** /api/v1/cloud-ai/knowledge-bases/{id} | Удаление базы знаний
*KnowledgeBasesApi* | [**downloadDocument**](docs/Api/KnowledgeBasesApi.md#downloaddocument) | **GET** /api/v1/cloud-ai/knowledge-bases/{id}/documents/{document_id}/download | Скачивание файла документа
*KnowledgeBasesApi* | [**getKnowledgebase**](docs/Api/KnowledgeBasesApi.md#getknowledgebase) | **GET** /api/v1/cloud-ai/knowledge-bases/{id} | Получение базы знаний со списком документов
*KnowledgeBasesApi* | [**getKnowledgebaseDocumentsV2**](docs/Api/KnowledgeBasesApi.md#getknowledgebasedocumentsv2) | **GET** /api/v2/cloud-ai/knowledge-bases/{id}/documents | Получение списка документов базы знаний
*KnowledgeBasesApi* | [**getKnowledgebaseV3**](docs/Api/KnowledgeBasesApi.md#getknowledgebasev3) | **GET** /api/v3/cloud-ai/knowledge-bases/{id} | Получение базы знаний
*KnowledgeBasesApi* | [**getKnowledgebases**](docs/Api/KnowledgeBasesApi.md#getknowledgebases) | **GET** /api/v1/cloud-ai/knowledge-bases | Получение списка баз знаний (v1)
*KnowledgeBasesApi* | [**getKnowledgebasesV2**](docs/Api/KnowledgeBasesApi.md#getknowledgebasesv2) | **GET** /api/v2/cloud-ai/knowledge-bases | Получение списка баз знаний (v2)
*KnowledgeBasesApi* | [**getKnowledgebasesV3**](docs/Api/KnowledgeBasesApi.md#getknowledgebasesv3) | **GET** /api/v3/cloud-ai/knowledge-bases | Получение списка баз знаний
*KnowledgeBasesApi* | [**linkKnowledgebaseToAgent**](docs/Api/KnowledgeBasesApi.md#linkknowledgebasetoagent) | **POST** /api/v1/cloud-ai/knowledge-bases/{id}/link/{agent_id} | Привязка базы знаний к агенту
*KnowledgeBasesApi* | [**reindexDocument**](docs/Api/KnowledgeBasesApi.md#reindexdocument) | **POST** /api/v1/cloud-ai/knowledge-bases/{id}/documents/{document_id}/reindex | Переиндексация документа
*KnowledgeBasesApi* | [**unlinkKnowledgebaseFromAgent**](docs/Api/KnowledgeBasesApi.md#unlinkknowledgebasefromagent) | **DELETE** /api/v1/cloud-ai/knowledge-bases/{id}/link/{agent_id} | Отвязка базы знаний от агента
*KnowledgeBasesApi* | [**updateKnowledgebase**](docs/Api/KnowledgeBasesApi.md#updateknowledgebase) | **PATCH** /api/v1/cloud-ai/knowledge-bases/{id} | Изменение базы знаний
*KnowledgeBasesApi* | [**updateKnowledgebaseAgentLink**](docs/Api/KnowledgeBasesApi.md#updateknowledgebaseagentlink) | **PATCH** /api/v1/cloud-ai/knowledge-bases/{id}/link/{agent_id} | Изменение режима поиска по базе знаний для агента
*KnowledgeBasesApi* | [**updateKnowledgebaseDocument**](docs/Api/KnowledgeBasesApi.md#updateknowledgebasedocument) | **PATCH** /api/v1/cloud-ai/knowledge-bases/{id}/documents/{document_id} | Изменение документа
*KnowledgeBasesApi* | [**uploadFilesToKnowledgebase**](docs/Api/KnowledgeBasesApi.md#uploadfilestoknowledgebase) | **POST** /api/v1/cloud-ai/knowledge-bases/{id}/upload | Загрузка файлов в базу знаний
*KubernetesApi* | [**createCluster**](docs/Api/KubernetesApi.md#createcluster) | **POST** /api/v1/k8s/clusters | Создание кластера
*KubernetesApi* | [**createClusterNodeGroup**](docs/Api/KubernetesApi.md#createclusternodegroup) | **POST** /api/v1/k8s/clusters/{cluster_id}/groups | Создание группы нод
*KubernetesApi* | [**deleteCluster**](docs/Api/KubernetesApi.md#deletecluster) | **DELETE** /api/v1/k8s/clusters/{cluster_id} | Удаление кластера
*KubernetesApi* | [**deleteClusterNode**](docs/Api/KubernetesApi.md#deleteclusternode) | **DELETE** /api/v1/k8s/clusters/{cluster_id}/nodes/{node_id} | Удаление ноды
*KubernetesApi* | [**deleteClusterNodeGroup**](docs/Api/KubernetesApi.md#deleteclusternodegroup) | **DELETE** /api/v1/k8s/clusters/{cluster_id}/groups/{group_id} | Удаление группы нод
*KubernetesApi* | [**deleteKubernetesAddons**](docs/Api/KubernetesApi.md#deletekubernetesaddons) | **DELETE** /api/v1/k8s/clusters/{cluster_id}/addons/{addon_id} | Удаление дополнения
*KubernetesApi* | [**getCluster**](docs/Api/KubernetesApi.md#getcluster) | **GET** /api/v1/k8s/clusters/{cluster_id} | Получение информации о кластере
*KubernetesApi* | [**getClusterKubeconfig**](docs/Api/KubernetesApi.md#getclusterkubeconfig) | **GET** /api/v1/k8s/clusters/{cluster_id}/kubeconfig | Получение файла kubeconfig
*KubernetesApi* | [**getClusterNodeGroup**](docs/Api/KubernetesApi.md#getclusternodegroup) | **GET** /api/v1/k8s/clusters/{cluster_id}/groups/{group_id} | Получение информации о группе нод
*KubernetesApi* | [**getClusterNodeGroups**](docs/Api/KubernetesApi.md#getclusternodegroups) | **GET** /api/v1/k8s/clusters/{cluster_id}/groups | Получение групп нод кластера
*KubernetesApi* | [**getClusterNodes**](docs/Api/KubernetesApi.md#getclusternodes) | **GET** /api/v1/k8s/clusters/{cluster_id}/nodes | Получение списка нод
*KubernetesApi* | [**getClusterNodesFromGroup**](docs/Api/KubernetesApi.md#getclusternodesfromgroup) | **GET** /api/v1/k8s/clusters/{cluster_id}/groups/{group_id}/nodes | Получение списка нод, принадлежащих группе
*KubernetesApi* | [**getClusters**](docs/Api/KubernetesApi.md#getclusters) | **GET** /api/v1/k8s/clusters | Получение списка кластеров
*KubernetesApi* | [**getK8SNetworkDrivers**](docs/Api/KubernetesApi.md#getk8snetworkdrivers) | **GET** /api/v1/k8s/network-drivers | Получение списка сетевых драйверов k8s
*KubernetesApi* | [**getK8SVersions**](docs/Api/KubernetesApi.md#getk8sversions) | **GET** /api/v1/k8s/k8s-versions | Получение списка версий k8s
*KubernetesApi* | [**getKubernetesAddons**](docs/Api/KubernetesApi.md#getkubernetesaddons) | **GET** /api/v1/k8s/clusters/{cluster_id}/addons | Получение списка установленных дополнений
*KubernetesApi* | [**getKubernetesAddonsConfig**](docs/Api/KubernetesApi.md#getkubernetesaddonsconfig) | **GET** /api/v1/k8s/clusters/{cluster_id}/addons-configs | Получение списка конфигураций дополнений
*KubernetesApi* | [**getKubernetesPresets**](docs/Api/KubernetesApi.md#getkubernetespresets) | **GET** /api/v1/presets/k8s | Получение списка тарифов
*KubernetesApi* | [**increaseCountOfNodesInGroup**](docs/Api/KubernetesApi.md#increasecountofnodesingroup) | **POST** /api/v1/k8s/clusters/{cluster_id}/groups/{group_id}/nodes | Увеличение количества нод в группе на указанное количество
*KubernetesApi* | [**postKubernetesAddons**](docs/Api/KubernetesApi.md#postkubernetesaddons) | **POST** /api/v1/k8s/clusters/{cluster_id}/addons | Установка дополнения
*KubernetesApi* | [**postKubernetesAddonsUpdate**](docs/Api/KubernetesApi.md#postkubernetesaddonsupdate) | **POST** /api/v1/k8s/clusters/{cluster_id}/addons/{addon_id} | Изменение конфигурации дополнения
*KubernetesApi* | [**reduceCountOfNodesInGroup**](docs/Api/KubernetesApi.md#reducecountofnodesingroup) | **DELETE** /api/v1/k8s/clusters/{cluster_id}/groups/{group_id}/nodes | Уменьшение количества нод в группе на указанное количество
*KubernetesApi* | [**updateCluster**](docs/Api/KubernetesApi.md#updatecluster) | **PATCH** /api/v1/k8s/clusters/{cluster_id} | Обновление информации о кластере
*KubernetesApi* | [**updateClusterVersion**](docs/Api/KubernetesApi.md#updateclusterversion) | **PATCH** /api/v1/k8s/clusters/{cluster_id}/versions/update | Обновление версии кластера
*LocationsApi* | [**getLocations**](docs/Api/LocationsApi.md#getlocations) | **GET** /api/v2/locations | Получение списка локаций
*MCPApi* | [**connectAgentToolToAgent**](docs/Api/MCPApi.md#connectagenttooltoagent) | **POST** /api/v1/cloud-ai/agents/{agent_id}/tools | Подключение MCP-инструмента к агенту
*MCPApi* | [**createAgentTool**](docs/Api/MCPApi.md#createagenttool) | **POST** /api/v1/cloud-ai/tools | Подключение собственного MCP-сервера
*MCPApi* | [**deleteAgentTool**](docs/Api/MCPApi.md#deleteagenttool) | **DELETE** /api/v1/cloud-ai/tools/{id} | Удаление MCP-инструмента
*MCPApi* | [**deleteMcpSearchSession**](docs/Api/MCPApi.md#deletemcpsearchsession) | **DELETE** /api/v1/mcp/search | Завершение сессии сервера MCP с поиском инструментов
*MCPApi* | [**deleteMcpSession**](docs/Api/MCPApi.md#deletemcpsession) | **DELETE** /api/v1/mcp | Завершение сессии сервера MCP
*MCPApi* | [**disconnectAgentToolFromAgent**](docs/Api/MCPApi.md#disconnectagenttoolfromagent) | **DELETE** /api/v1/cloud-ai/agents/{agent_id}/tools/{tool_id} | Отключение MCP-инструмента от агента
*MCPApi* | [**getAgentTool**](docs/Api/MCPApi.md#getagenttool) | **GET** /api/v1/cloud-ai/tools/{id} | Получение MCP-инструмента
*MCPApi* | [**getAgentToolOAuth2AuthorizeUrl**](docs/Api/MCPApi.md#getagenttooloauth2authorizeurl) | **GET** /api/v1/cloud-ai/tools/oauth2/authorize-url/{tool_id} | Получение ссылки на OAuth2-авторизацию инструмента
*MCPApi* | [**getAgentToolTemplatePrices**](docs/Api/MCPApi.md#getagenttooltemplateprices) | **GET** /api/v1/cloud-ai/tools/templates/prices | Получение цен системных инструментов
*MCPApi* | [**getAgentToolTemplates**](docs/Api/MCPApi.md#getagenttooltemplates) | **GET** /api/v1/cloud-ai/tools/templates/marketplace | Получение шаблонов MCP-инструментов из маркетплейса
*MCPApi* | [**getAgentTools**](docs/Api/MCPApi.md#getagenttools) | **GET** /api/v1/cloud-ai/tools | Получение списка MCP-инструментов
*MCPApi* | [**getAgentToolsByAgent**](docs/Api/MCPApi.md#getagenttoolsbyagent) | **GET** /api/v1/cloud-ai/agents/{agent_id}/tools | Получение MCP-инструментов агента
*MCPApi* | [**installAgentToolFromTemplate**](docs/Api/MCPApi.md#installagenttoolfromtemplate) | **POST** /api/v1/cloud-ai/tools/install | Установка MCP-инструмента из маркетплейса
*MCPApi* | [**openMcpSearchStream**](docs/Api/MCPApi.md#openmcpsearchstream) | **GET** /api/v1/mcp/search | Открытие потока событий сервера MCP с поиском инструментов
*MCPApi* | [**openMcpStream**](docs/Api/MCPApi.md#openmcpstream) | **GET** /api/v1/mcp | Открытие потока событий сервера MCP
*MCPApi* | [**refreshAgentToolMethods**](docs/Api/MCPApi.md#refreshagenttoolmethods) | **POST** /api/v1/cloud-ai/tools/{id}/refresh-methods | Обновление списка методов MCP-инструмента
*MCPApi* | [**sendMcpMessage**](docs/Api/MCPApi.md#sendmcpmessage) | **POST** /api/v1/mcp | Отправка JSON-RPC-сообщения серверу MCP
*MCPApi* | [**sendMcpSearchMessage**](docs/Api/MCPApi.md#sendmcpsearchmessage) | **POST** /api/v1/mcp/search | Отправка JSON-RPC-сообщения серверу MCP с поиском инструментов
*MCPApi* | [**updateAgentTool**](docs/Api/MCPApi.md#updateagenttool) | **PUT** /api/v1/cloud-ai/tools/{id} | Изменение MCP-инструмента
*MCPApi* | [**updateAgentToolConnection**](docs/Api/MCPApi.md#updateagenttoolconnection) | **PUT** /api/v1/cloud-ai/agents/{agent_id}/tools/{tool_id} | Изменение разрешённых методов MCP-инструмента у агента
*MailApi* | [**createDomainMailbox**](docs/Api/MailApi.md#createdomainmailbox) | **POST** /api/v1/mail/domains/{domain} | Создание почтового ящика
*MailApi* | [**createDomainMailboxV2**](docs/Api/MailApi.md#createdomainmailboxv2) | **POST** /api/v2/mail/domains/{domain} | Создание почтового ящика
*MailApi* | [**createMultipleDomainMailboxes**](docs/Api/MailApi.md#createmultipledomainmailboxes) | **POST** /api/v1/mail/domains/{domain}/batch | Множественное создание почтовых ящиков
*MailApi* | [**createMultipleDomainMailboxesV2**](docs/Api/MailApi.md#createmultipledomainmailboxesv2) | **POST** /api/v2/mail/domains/{domain}/batch | Множественное создание почтовых ящиков
*MailApi* | [**deleteMailbox**](docs/Api/MailApi.md#deletemailbox) | **DELETE** /api/v1/mail/domains/{domain}/mailboxes/{mailbox} | Удаление почтового ящика
*MailApi* | [**getAllMailboxesV2**](docs/Api/MailApi.md#getallmailboxesv2) | **GET** /api/v2/mail | Получение списка всех почтовых ящиков аккаунта
*MailApi* | [**getDomainMailInfo**](docs/Api/MailApi.md#getdomainmailinfo) | **GET** /api/v1/mail/domains/{domain}/info | Получение почтовой информации о домене
*MailApi* | [**getDomainMailboxes**](docs/Api/MailApi.md#getdomainmailboxes) | **GET** /api/v1/mail/domains/{domain} | Получение списка почтовых ящиков домена
*MailApi* | [**getMailbox**](docs/Api/MailApi.md#getmailbox) | **GET** /api/v1/mail/domains/{domain}/mailboxes/{mailbox} | Получение почтового ящика
*MailApi* | [**getMailboxV2**](docs/Api/MailApi.md#getmailboxv2) | **GET** /api/v2/mail/domains/{domain}/mailboxes/{mailbox} | Получение почтового ящика
*MailApi* | [**getMailboxes**](docs/Api/MailApi.md#getmailboxes) | **GET** /api/v1/mail | Получение списка почтовых ящиков аккаунта
*MailApi* | [**updateDomainMailInfo**](docs/Api/MailApi.md#updatedomainmailinfo) | **PATCH** /api/v1/mail/domains/{domain}/info | Изменение почтовой информации о домене
*MailApi* | [**updateMailbox**](docs/Api/MailApi.md#updatemailbox) | **PATCH** /api/v1/mail/domains/{domain}/mailboxes/{mailbox} | Изменение почтового ящика
*MailApi* | [**updateMailboxV2**](docs/Api/MailApi.md#updatemailboxv2) | **PATCH** /api/v2/mail/domains/{domain}/mailboxes/{mailbox} | Изменение почтового ящика
*NetworkDrivesApi* | [**createNetworkDrive**](docs/Api/NetworkDrivesApi.md#createnetworkdrive) | **POST** /api/v1/network-drives | Создание сетевого диска
*NetworkDrivesApi* | [**deleteNetworkDrive**](docs/Api/NetworkDrivesApi.md#deletenetworkdrive) | **DELETE** /api/v1/network-drives/{network_drive_id} | Удаление сетевого диска по идентификатору
*NetworkDrivesApi* | [**getNetworkDrive**](docs/Api/NetworkDrivesApi.md#getnetworkdrive) | **GET** /api/v1/network-drives/{network_drive_id} | Получение сетевого диска
*NetworkDrivesApi* | [**getNetworkDrives**](docs/Api/NetworkDrivesApi.md#getnetworkdrives) | **GET** /api/v1/network-drives | Получение списка cетевых дисков
*NetworkDrivesApi* | [**getNetworkDrivesAvailableResources**](docs/Api/NetworkDrivesApi.md#getnetworkdrivesavailableresources) | **GET** /api/v1/network-drives/available-resources | Получение списка сервисов доступных для подключения диска
*NetworkDrivesApi* | [**getNetworkDrivesPresets**](docs/Api/NetworkDrivesApi.md#getnetworkdrivespresets) | **GET** /api/v1/presets/network-drives | Получение списка доступных тарифов для сетевого диска
*NetworkDrivesApi* | [**mountNetworkDrive**](docs/Api/NetworkDrivesApi.md#mountnetworkdrive) | **POST** /api/v1/network-drives/{network_drive_id}/mount | Подключить сетевой диск к сервису
*NetworkDrivesApi* | [**unmountNetworkDrive**](docs/Api/NetworkDrivesApi.md#unmountnetworkdrive) | **POST** /api/v1/network-drives/{network_drive_id}/unmount | Отключить сетевой диск от сервиса
*NetworkDrivesApi* | [**updateNetworkDrive**](docs/Api/NetworkDrivesApi.md#updatenetworkdrive) | **PATCH** /api/v1/network-drives/{network_drive_id} | Изменение сетевого диска по ID
*PaymentsApi* | [**getAccountDeductions**](docs/Api/PaymentsApi.md#getaccountdeductions) | **GET** /api/v1/account/charges | Получение истории списаний
*PaymentsApi* | [**getFinances**](docs/Api/PaymentsApi.md#getfinances) | **GET** /api/v1/account/finances | Получение платежной информации
*PaymentsApi* | [**getServicePrices**](docs/Api/PaymentsApi.md#getserviceprices) | **GET** /api/v1/account/services/cost | Получение стоимости сервисов
*ProjectsApi* | [**addBalancerToProject**](docs/Api/ProjectsApi.md#addbalancertoproject) | **POST** /api/v1/projects/{project_id}/resources/balancers | Добавление балансировщика в проект
*ProjectsApi* | [**addClusterToProject**](docs/Api/ProjectsApi.md#addclustertoproject) | **POST** /api/v1/projects/{project_id}/resources/clusters | Добавление кластера в проект
*ProjectsApi* | [**addDatabaseToProject**](docs/Api/ProjectsApi.md#adddatabasetoproject) | **POST** /api/v1/projects/{project_id}/resources/databases | Добавление базы данных в проект
*ProjectsApi* | [**addDedicatedServerToProject**](docs/Api/ProjectsApi.md#adddedicatedservertoproject) | **POST** /api/v1/projects/{project_id}/resources/dedicated | Добавление выделенного сервера в проект
*ProjectsApi* | [**addServerToProject**](docs/Api/ProjectsApi.md#addservertoproject) | **POST** /api/v1/projects/{project_id}/resources/servers | Добавление сервера в проект
*ProjectsApi* | [**addStorageToProject**](docs/Api/ProjectsApi.md#addstoragetoproject) | **POST** /api/v1/projects/{project_id}/resources/buckets | Добавление хранилища в проект
*ProjectsApi* | [**createProject**](docs/Api/ProjectsApi.md#createproject) | **POST** /api/v1/projects | Создание проекта
*ProjectsApi* | [**deleteProject**](docs/Api/ProjectsApi.md#deleteproject) | **DELETE** /api/v1/projects/{project_id} | Удаление проекта
*ProjectsApi* | [**getAccountBalancers**](docs/Api/ProjectsApi.md#getaccountbalancers) | **GET** /api/v1/projects/resources/balancers | Получение списка всех балансировщиков на аккаунте
*ProjectsApi* | [**getAccountClusters**](docs/Api/ProjectsApi.md#getaccountclusters) | **GET** /api/v1/projects/resources/clusters | Получение списка всех кластеров на аккаунте
*ProjectsApi* | [**getAccountDatabases**](docs/Api/ProjectsApi.md#getaccountdatabases) | **GET** /api/v1/projects/resources/databases | Получение списка всех баз данных на аккаунте
*ProjectsApi* | [**getAccountDedicatedServers**](docs/Api/ProjectsApi.md#getaccountdedicatedservers) | **GET** /api/v1/projects/resources/dedicated | Получение списка всех выделенных серверов на аккаунте
*ProjectsApi* | [**getAccountServers**](docs/Api/ProjectsApi.md#getaccountservers) | **GET** /api/v1/projects/resources/servers | Получение списка всех серверов на аккаунте
*ProjectsApi* | [**getAccountStorages**](docs/Api/ProjectsApi.md#getaccountstorages) | **GET** /api/v1/projects/resources/buckets | Получение списка всех хранилищ на аккаунте
*ProjectsApi* | [**getAllProjectResources**](docs/Api/ProjectsApi.md#getallprojectresources) | **GET** /api/v1/projects/{project_id}/resources | Получение всех ресурсов проекта
*ProjectsApi* | [**getProject**](docs/Api/ProjectsApi.md#getproject) | **GET** /api/v1/projects/{project_id} | Получение проекта по ID
*ProjectsApi* | [**getProjectBalancers**](docs/Api/ProjectsApi.md#getprojectbalancers) | **GET** /api/v1/projects/{project_id}/resources/balancers | Получение списка балансировщиков проекта
*ProjectsApi* | [**getProjectClusters**](docs/Api/ProjectsApi.md#getprojectclusters) | **GET** /api/v1/projects/{project_id}/resources/clusters | Получение списка кластеров проекта
*ProjectsApi* | [**getProjectDatabases**](docs/Api/ProjectsApi.md#getprojectdatabases) | **GET** /api/v1/projects/{project_id}/resources/databases | Получение списка баз данных проекта
*ProjectsApi* | [**getProjectDedicatedServers**](docs/Api/ProjectsApi.md#getprojectdedicatedservers) | **GET** /api/v1/projects/{project_id}/resources/dedicated | Получение списка выделенных серверов проекта
*ProjectsApi* | [**getProjectServers**](docs/Api/ProjectsApi.md#getprojectservers) | **GET** /api/v1/projects/{project_id}/resources/servers | Получение списка серверов проекта
*ProjectsApi* | [**getProjectStorages**](docs/Api/ProjectsApi.md#getprojectstorages) | **GET** /api/v1/projects/{project_id}/resources/buckets | Получение списка хранилищ проекта
*ProjectsApi* | [**getProjects**](docs/Api/ProjectsApi.md#getprojects) | **GET** /api/v1/projects | Получение списка проектов
*ProjectsApi* | [**transferResourceToAnotherProject**](docs/Api/ProjectsApi.md#transferresourcetoanotherproject) | **PUT** /api/v1/projects/{project_id}/resources/transfer | Перенести ресурс в другой проект
*ProjectsApi* | [**updateProject**](docs/Api/ProjectsApi.md#updateproject) | **PUT** /api/v1/projects/{project_id} | Изменение проекта
*RoutersApi* | [**addNetworks**](docs/Api/RoutersApi.md#addnetworks) | **POST** /api/v1/routers/{router_id}/networks | Подключение сетей к роутеру
*RoutersApi* | [**createRouter**](docs/Api/RoutersApi.md#createrouter) | **POST** /api/v1/routers | Создание роутера
*RoutersApi* | [**deleteDnat**](docs/Api/RoutersApi.md#deletednat) | **DELETE** /api/v1/routers/{router_id}/dnat-rules/{dnat_id} | Удаление правила проброса портов
*RoutersApi* | [**deleteRouter**](docs/Api/RoutersApi.md#deleterouter) | **DELETE** /api/v1/routers/{router_id} | Удаление роутера
*RoutersApi* | [**deleteRouterNat**](docs/Api/RoutersApi.md#deleterouternat) | **DELETE** /api/v1/routers/{router_id}/networks/{network_name}/nat | Выключение NAT для сети
*RoutersApi* | [**deleteRouterNetwork**](docs/Api/RoutersApi.md#deleterouternetwork) | **DELETE** /api/v1/routers/{router_id}/networks/{network_name} | Удаление сети из роутера
*RoutersApi* | [**deleteStaticRoute**](docs/Api/RoutersApi.md#deletestaticroute) | **DELETE** /api/v1/routers/{router_id}/static-routes/{static_route_id} | Удаление статического маршрута
*RoutersApi* | [**getAvailableStaticRoutes**](docs/Api/RoutersApi.md#getavailablestaticroutes) | **GET** /api/v1/routers/{router_id}/static-routes/available | Получение доступных подсетей для статических маршрутов
*RoutersApi* | [**getDnat**](docs/Api/RoutersApi.md#getdnat) | **GET** /api/v1/routers/{router_id}/dnat-rules | Получение списка правил проброса портов
*RoutersApi* | [**getDnatRule**](docs/Api/RoutersApi.md#getdnatrule) | **GET** /api/v1/routers/{router_id}/dnat-rules/{dnat_id} | Получение правила проброса портов
*RoutersApi* | [**getNetworks**](docs/Api/RoutersApi.md#getnetworks) | **GET** /api/v1/routers/{router_id}/networks | Получение списка сетей роутера
*RoutersApi* | [**getRouter**](docs/Api/RoutersApi.md#getrouter) | **GET** /api/v1/routers/{router_id} | Получение информации о роутере
*RoutersApi* | [**getRouterAvailableNetworks**](docs/Api/RoutersApi.md#getrouteravailablenetworks) | **GET** /api/v1/routers/networks/available | Получение списка доступных сетей
*RoutersApi* | [**getRouterPresets**](docs/Api/RoutersApi.md#getrouterpresets) | **GET** /api/v1/presets/routers | Получение списка тарифов роутеров
*RoutersApi* | [**getRouterStatistics**](docs/Api/RoutersApi.md#getrouterstatistics) | **GET** /api/v1/routers/{router_id}/statistics/{time_from}/{period}/{keys} | Получение статистики роутера
*RoutersApi* | [**getRouters**](docs/Api/RoutersApi.md#getrouters) | **GET** /api/v1/routers | Получение списка роутеров
*RoutersApi* | [**getStaticRoutes**](docs/Api/RoutersApi.md#getstaticroutes) | **GET** /api/v1/routers/{router_id}/static-routes | Получение списка статических маршрутов
*RoutersApi* | [**patchNetwork**](docs/Api/RoutersApi.md#patchnetwork) | **PATCH** /api/v1/routers/{router_id}/networks/{network_name} | Обновление информации о сети
*RoutersApi* | [**patchNetworks**](docs/Api/RoutersApi.md#patchnetworks) | **PATCH** /api/v1/routers/{router_id}/networks | Обновление сетей роутера
*RoutersApi* | [**postDnat**](docs/Api/RoutersApi.md#postdnat) | **POST** /api/v1/routers/{router_id}/dnat-rules | Добавление правила проброса портов
*RoutersApi* | [**postStaticRoute**](docs/Api/RoutersApi.md#poststaticroute) | **POST** /api/v1/routers/{router_id}/static-routes | Добавление статического маршрута
*RoutersApi* | [**updateRouter**](docs/Api/RoutersApi.md#updaterouter) | **PATCH** /api/v1/routers/{router_id} | Обновление информации о роутере
*RoutersApi* | [**updateRouterNat**](docs/Api/RoutersApi.md#updaterouternat) | **PATCH** /api/v1/routers/{router_id}/networks/{network_name}/nat | Включение NAT для сети
*S3Api* | [**addStorageSubdomainCertificate**](docs/Api/S3Api.md#addstoragesubdomaincertificate) | **POST** /api/v1/storages/certificates/generate | Добавление сертификата для поддомена хранилища
*S3Api* | [**addStorageSubdomains**](docs/Api/S3Api.md#addstoragesubdomains) | **POST** /api/v1/storages/buckets/{bucket_id}/subdomains | Добавление поддоменов для хранилища
*S3Api* | [**createStorage**](docs/Api/S3Api.md#createstorage) | **POST** /api/v1/storages/buckets | Создание хранилища
*S3Api* | [**deleteStorage**](docs/Api/S3Api.md#deletestorage) | **DELETE** /api/v1/storages/buckets/{bucket_id} | Удаление хранилища на аккаунте
*S3Api* | [**deleteStorageSubdomains**](docs/Api/S3Api.md#deletestoragesubdomains) | **DELETE** /api/v1/storages/buckets/{bucket_id}/subdomains | Удаление поддоменов хранилища
*S3Api* | [**getStorage**](docs/Api/S3Api.md#getstorage) | **GET** /api/v1/storages/buckets/{bucket_id} | Получение хранилища по ID
*S3Api* | [**getStorageSubdomains**](docs/Api/S3Api.md#getstoragesubdomains) | **GET** /api/v1/storages/buckets/{bucket_id}/subdomains | Получение списка поддоменов хранилища
*S3Api* | [**getStorageTransferStatus**](docs/Api/S3Api.md#getstoragetransferstatus) | **GET** /api/v1/storages/buckets/{bucket_id}/transfer-status | Получение статуса переноса хранилища от стороннего S3 в Timeweb Cloud
*S3Api* | [**getStorageUsers**](docs/Api/S3Api.md#getstorageusers) | **GET** /api/v1/storages/users | Получение списка пользователей хранилищ аккаунта
*S3Api* | [**getStorages**](docs/Api/S3Api.md#getstorages) | **GET** /api/v1/storages/buckets | Получение списка хранилищ аккаунта
*S3Api* | [**getStoragesPresets**](docs/Api/S3Api.md#getstoragespresets) | **GET** /api/v1/presets/storages | Получение списка тарифов для хранилищ
*S3Api* | [**transferStorage**](docs/Api/S3Api.md#transferstorage) | **POST** /api/v1/storages/transfer | Перенос хранилища от стороннего провайдера S3 в Timeweb Cloud
*S3Api* | [**updateStorage**](docs/Api/S3Api.md#updatestorage) | **PATCH** /api/v1/storages/buckets/{bucket_id} | Изменение хранилища на аккаунте
*S3Api* | [**updateStorageUser**](docs/Api/S3Api.md#updatestorageuser) | **PATCH** /api/v1/storages/users/{user_id} | Изменение пароля пользователя-администратора хранилища
*SSHApi* | [**addKeyToServer**](docs/Api/SSHApi.md#addkeytoserver) | **POST** /api/v1/servers/{server_id}/ssh-keys | Добавление SSH-ключей на сервер
*SSHApi* | [**createKey**](docs/Api/SSHApi.md#createkey) | **POST** /api/v1/ssh-keys | Создание SSH-ключа
*SSHApi* | [**deleteKey**](docs/Api/SSHApi.md#deletekey) | **DELETE** /api/v1/ssh-keys/{ssh_key_id} | Удаление SSH-ключа по ID
*SSHApi* | [**deleteKeyFromServer**](docs/Api/SSHApi.md#deletekeyfromserver) | **DELETE** /api/v1/servers/{server_id}/ssh-keys/{ssh_key_id} | Удаление SSH-ключей с сервера
*SSHApi* | [**getKey**](docs/Api/SSHApi.md#getkey) | **GET** /api/v1/ssh-keys/{ssh_key_id} | Получение SSH-ключа по ID
*SSHApi* | [**getKeys**](docs/Api/SSHApi.md#getkeys) | **GET** /api/v1/ssh-keys | Получение списка SSH-ключей
*SSHApi* | [**updateKey**](docs/Api/SSHApi.md#updatekey) | **PATCH** /api/v1/ssh-keys/{ssh_key_id} | Изменение SSH-ключа по ID
*ServersApi* | [**addServerIP**](docs/Api/ServersApi.md#addserverip) | **POST** /api/v1/servers/{server_id}/ips | Добавление IP-адреса сервера
*ServersApi* | [**cloneServer**](docs/Api/ServersApi.md#cloneserver) | **POST** /api/v1/servers/{server_id}/clone | Клонирование сервера
*ServersApi* | [**commitRestorePoint**](docs/Api/ServersApi.md#commitrestorepoint) | **POST** /api/v1/restore-points/{vds_id}/commit | Фиксация снапшота
*ServersApi* | [**createRestorePoint**](docs/Api/ServersApi.md#createrestorepoint) | **POST** /api/v1/restore-points/{vds_id}/create | Создание снапшота
*ServersApi* | [**createServer**](docs/Api/ServersApi.md#createserver) | **POST** /api/v1/servers | Создание сервера
*ServersApi* | [**createServerDisk**](docs/Api/ServersApi.md#createserverdisk) | **POST** /api/v1/servers/{server_id}/disks | Создание диска сервера
*ServersApi* | [**createServerDiskBackup**](docs/Api/ServersApi.md#createserverdiskbackup) | **POST** /api/v1/servers/{server_id}/disks/{disk_id}/backups | Создание бэкапа диска сервера
*ServersApi* | [**createServerDiskBackupDownloadUrl**](docs/Api/ServersApi.md#createserverdiskbackupdownloadurl) | **POST** /api/v1/servers/{server_id}/disks/{disk_id}/backups/{backup_id}/download-url | Получение ссылки для скачивания бэкапа диска сервера
*ServersApi* | [**deleteServer**](docs/Api/ServersApi.md#deleteserver) | **DELETE** /api/v1/servers/{server_id} | Удаление сервера
*ServersApi* | [**deleteServerDisk**](docs/Api/ServersApi.md#deleteserverdisk) | **DELETE** /api/v1/servers/{server_id}/disks/{disk_id} | Удаление диска сервера
*ServersApi* | [**deleteServerDiskBackup**](docs/Api/ServersApi.md#deleteserverdiskbackup) | **DELETE** /api/v1/servers/{server_id}/disks/{disk_id}/backups/{backup_id} | Удаление бэкапа диска сервера
*ServersApi* | [**deleteServerIP**](docs/Api/ServersApi.md#deleteserverip) | **DELETE** /api/v1/servers/{server_id}/ips | Удаление IP-адреса сервера
*ServersApi* | [**getConfigurators**](docs/Api/ServersApi.md#getconfigurators) | **GET** /api/v1/configurator/servers | Получение списка конфигураторов серверов
*ServersApi* | [**getOsList**](docs/Api/ServersApi.md#getoslist) | **GET** /api/v1/os/servers | Получение списка операционных систем
*ServersApi* | [**getRestorePoint**](docs/Api/ServersApi.md#getrestorepoint) | **GET** /api/v1/restore-points/{vds_id} | Получение снапшота сервера
*ServersApi* | [**getRestorePoints**](docs/Api/ServersApi.md#getrestorepoints) | **GET** /api/v1/restore-points | Получение списка снапшотов
*ServersApi* | [**getServer**](docs/Api/ServersApi.md#getserver) | **GET** /api/v1/servers/{server_id} | Получение сервера
*ServersApi* | [**getServerDisk**](docs/Api/ServersApi.md#getserverdisk) | **GET** /api/v1/servers/{server_id}/disks/{disk_id} | Получение диска сервера
*ServersApi* | [**getServerDiskAutoBackupSettings**](docs/Api/ServersApi.md#getserverdiskautobackupsettings) | **GET** /api/v1/servers/{server_id}/disks/{disk_id}/auto-backups | Получить настройки автобэкапов диска сервера
*ServersApi* | [**getServerDiskBackup**](docs/Api/ServersApi.md#getserverdiskbackup) | **GET** /api/v1/servers/{server_id}/disks/{disk_id}/backups/{backup_id} | Получение бэкапа диска сервера
*ServersApi* | [**getServerDiskBackups**](docs/Api/ServersApi.md#getserverdiskbackups) | **GET** /api/v1/servers/{server_id}/disks/{disk_id}/backups | Получение списка бэкапов диска сервера
*ServersApi* | [**getServerDisks**](docs/Api/ServersApi.md#getserverdisks) | **GET** /api/v1/servers/{server_id}/disks | Получение списка дисков сервера
*ServersApi* | [**getServerIPs**](docs/Api/ServersApi.md#getserverips) | **GET** /api/v1/servers/{server_id}/ips | Получение списка IP-адресов сервера
*ServersApi* | [**getServerLogs**](docs/Api/ServersApi.md#getserverlogs) | **GET** /api/v1/servers/{server_id}/logs | Получение списка логов сервера
*ServersApi* | [**getServerStatistics**](docs/Api/ServersApi.md#getserverstatistics) | **GET** /api/v1/servers/{server_id}/statistics | Получение статистики сервера
*ServersApi* | [**getServerStatisticsNew**](docs/Api/ServersApi.md#getserverstatisticsnew) | **GET** /api/v1/servers/{server_id}/statistics/{time_from}/{period}/{keys} | Получение статистики сервера
*ServersApi* | [**getServers**](docs/Api/ServersApi.md#getservers) | **GET** /api/v1/servers | Получение списка серверов
*ServersApi* | [**getServersPresets**](docs/Api/ServersApi.md#getserverspresets) | **GET** /api/v1/presets/servers | Получение списка тарифов серверов
*ServersApi* | [**getSoftware**](docs/Api/ServersApi.md#getsoftware) | **GET** /api/v1/software/servers | Получение списка ПО из маркетплейса
*ServersApi* | [**hardShutdownServer**](docs/Api/ServersApi.md#hardshutdownserver) | **POST** /api/v1/servers/{server_id}/hard-shutdown | Принудительное выключение сервера
*ServersApi* | [**imageUnmountAndServerReload**](docs/Api/ServersApi.md#imageunmountandserverreload) | **POST** /api/v1/servers/{server_id}/image-unmount | Отмонтирование ISO образа и перезагрузка сервера
*ServersApi* | [**performActionOnBackup**](docs/Api/ServersApi.md#performactiononbackup) | **POST** /api/v1/servers/{server_id}/disks/{disk_id}/backups/{backup_id}/action | Выполнение действия над бэкапом диска сервера
*ServersApi* | [**performActionOnServer**](docs/Api/ServersApi.md#performactiononserver) | **POST** /api/v1/servers/{server_id}/action | Выполнение действия над сервером
*ServersApi* | [**rebootServer**](docs/Api/ServersApi.md#rebootserver) | **POST** /api/v1/servers/{server_id}/reboot | Перезагрузка сервера
*ServersApi* | [**rebootServerHard**](docs/Api/ServersApi.md#rebootserverhard) | **POST** /api/v1/servers/{server_id}/hard-reboot | Принудительная перезагрузка сервера
*ServersApi* | [**resetServerPassword**](docs/Api/ServersApi.md#resetserverpassword) | **POST** /api/v1/servers/{server_id}/reset-password | Сброс пароля сервера
*ServersApi* | [**rollbackRestorePoint**](docs/Api/ServersApi.md#rollbackrestorepoint) | **POST** /api/v1/restore-points/{vds_id}/rollback | Откат к снапшоту
*ServersApi* | [**shutdownServer**](docs/Api/ServersApi.md#shutdownserver) | **POST** /api/v1/servers/{server_id}/shutdown | Выключение сервера
*ServersApi* | [**startServer**](docs/Api/ServersApi.md#startserver) | **POST** /api/v1/servers/{server_id}/start | Запуск сервера
*ServersApi* | [**updateServer**](docs/Api/ServersApi.md#updateserver) | **PATCH** /api/v1/servers/{server_id} | Изменение сервера
*ServersApi* | [**updateServerDisk**](docs/Api/ServersApi.md#updateserverdisk) | **PATCH** /api/v1/servers/{server_id}/disks/{disk_id} | Изменение параметров диска сервера
*ServersApi* | [**updateServerDiskAutoBackupSettings**](docs/Api/ServersApi.md#updateserverdiskautobackupsettings) | **PATCH** /api/v1/servers/{server_id}/disks/{disk_id}/auto-backups | Изменение настроек автобэкапов диска сервера
*ServersApi* | [**updateServerDiskBackup**](docs/Api/ServersApi.md#updateserverdiskbackup) | **PATCH** /api/v1/servers/{server_id}/disks/{disk_id}/backups/{backup_id} | Изменение бэкапа диска сервера
*ServersApi* | [**updateServerIP**](docs/Api/ServersApi.md#updateserverip) | **PATCH** /api/v1/servers/{server_id}/ips | Изменение IP-адреса сервера
*ServersApi* | [**updateServerNAT**](docs/Api/ServersApi.md#updateservernat) | **PATCH** /api/v1/servers/{server_id}/local-networks/nat-mode | Изменение правил маршрутизации трафика сервера (NAT)
*ServersApi* | [**updateServerOSBootMode**](docs/Api/ServersApi.md#updateserverosbootmode) | **POST** /api/v1/servers/{server_id}/boot-mode | Выбор типа загрузки операционной системы сервера
*VPCApi* | [**createVPC**](docs/Api/VPCApi.md#createvpc) | **POST** /api/v2/vpcs | Создание VPC
*VPCApi* | [**deleteVPC**](docs/Api/VPCApi.md#deletevpc) | **DELETE** /api/v1/vpcs/{vpc_id} | Удаление VPC по ID сети
*VPCApi* | [**getVPC**](docs/Api/VPCApi.md#getvpc) | **GET** /api/v2/vpcs/{vpc_id} | Получение VPC
*VPCApi* | [**getVPCPorts**](docs/Api/VPCApi.md#getvpcports) | **GET** /api/v1/vpcs/{vpc_id}/ports | Получение списка портов для VPC
*VPCApi* | [**getVPCServices**](docs/Api/VPCApi.md#getvpcservices) | **GET** /api/v2/vpcs/{vpc_id}/services | Получение списка сервисов в VPC
*VPCApi* | [**getVPCs**](docs/Api/VPCApi.md#getvpcs) | **GET** /api/v2/vpcs | Получение списка VPCs
*VPCApi* | [**updateVPCs**](docs/Api/VPCApi.md#updatevpcs) | **PATCH** /api/v2/vpcs/{vpc_id} | Изменение VPC по ID сети

## Models

- [AddAiSolutionTelegramBot201Response](docs/Model/AddAiSolutionTelegramBot201Response.md)
- [AddBalancerToProject200Response](docs/Model/AddBalancerToProject200Response.md)
- [AddBalancerToProjectRequest](docs/Model/AddBalancerToProjectRequest.md)
- [AddBitbucket](docs/Model/AddBitbucket.md)
- [AddCdnCertificate422Response](docs/Model/AddCdnCertificate422Response.md)
- [AddCertificate](docs/Model/AddCertificate.md)
- [AddClusterToProjectRequest](docs/Model/AddClusterToProjectRequest.md)
- [AddCountries](docs/Model/AddCountries.md)
- [AddCountriesToAllowedList201Response](docs/Model/AddCountriesToAllowedList201Response.md)
- [AddCountriesToAllowedListRequest](docs/Model/AddCountriesToAllowedListRequest.md)
- [AddDatabaseToProjectRequest](docs/Model/AddDatabaseToProjectRequest.md)
- [AddDedicatedServerToProjectRequest](docs/Model/AddDedicatedServerToProjectRequest.md)
- [AddGit](docs/Model/AddGit.md)
- [AddGithub](docs/Model/AddGithub.md)
- [AddGitlab](docs/Model/AddGitlab.md)
- [AddIPsToAllowedList201Response](docs/Model/AddIPsToAllowedList201Response.md)
- [AddIPsToAllowedListRequest](docs/Model/AddIPsToAllowedListRequest.md)
- [AddIPsToBalancerRequest](docs/Model/AddIPsToBalancerRequest.md)
- [AddIps](docs/Model/AddIps.md)
- [AddKeyToServerRequest](docs/Model/AddKeyToServerRequest.md)
- [AddProvider201Response](docs/Model/AddProvider201Response.md)
- [AddServerIP201Response](docs/Model/AddServerIP201Response.md)
- [AddServerIPRequest](docs/Model/AddServerIPRequest.md)
- [AddServerToProjectRequest](docs/Model/AddServerToProjectRequest.md)
- [AddStorageSubdomainCertificateRequest](docs/Model/AddStorageSubdomainCertificateRequest.md)
- [AddStorageSubdomains200Response](docs/Model/AddStorageSubdomains200Response.md)
- [AddStorageSubdomainsRequest](docs/Model/AddStorageSubdomainsRequest.md)
- [AddStorageToProjectRequest](docs/Model/AddStorageToProjectRequest.md)
- [AddSubdomain201Response](docs/Model/AddSubdomain201Response.md)
- [AddTokenPackage](docs/Model/AddTokenPackage.md)
- [AddedSubdomain](docs/Model/AddedSubdomain.md)
- [AddonConfigOut](docs/Model/AddonConfigOut.md)
- [AddonOut](docs/Model/AddonOut.md)
- [AddonsConfigResponse](docs/Model/AddonsConfigResponse.md)
- [AddonsResponse](docs/Model/AddonsResponse.md)
- [Agent](docs/Model/Agent.md)
- [AgentAdditionalModel](docs/Model/AgentAdditionalModel.md)
- [AgentEntityLimit](docs/Model/AgentEntityLimit.md)
- [AgentModelSettings](docs/Model/AgentModelSettings.md)
- [AgentSettings](docs/Model/AgentSettings.md)
- [AgentSkill](docs/Model/AgentSkill.md)
- [AgentTokenStatistic](docs/Model/AgentTokenStatistic.md)
- [AgentToolsInner](docs/Model/AgentToolsInner.md)
- [AgentV3](docs/Model/AgentV3.md)
- [AgentV3KnowledgeBasesInner](docs/Model/AgentV3KnowledgeBasesInner.md)
- [AgentWidgetSettings](docs/Model/AgentWidgetSettings.md)
- [AiGatewayBatch](docs/Model/AiGatewayBatch.md)
- [AiGatewayBatchCreateRequest](docs/Model/AiGatewayBatchCreateRequest.md)
- [AiGatewayBatchList](docs/Model/AiGatewayBatchList.md)
- [AiGatewayBatchRequestCounts](docs/Model/AiGatewayBatchRequestCounts.md)
- [AiGatewayChatCompletion](docs/Model/AiGatewayChatCompletion.md)
- [AiGatewayChatCompletionChoicesInner](docs/Model/AiGatewayChatCompletionChoicesInner.md)
- [AiGatewayChatCompletionChunk](docs/Model/AiGatewayChatCompletionChunk.md)
- [AiGatewayChatCompletionChunkChoicesInner](docs/Model/AiGatewayChatCompletionChunkChoicesInner.md)
- [AiGatewayChatCompletionRequest](docs/Model/AiGatewayChatCompletionRequest.md)
- [AiGatewayChatCompletionRequestStreamOptions](docs/Model/AiGatewayChatCompletionRequestStreamOptions.md)
- [AiGatewayChatMessage](docs/Model/AiGatewayChatMessage.md)
- [AiGatewayCompletion](docs/Model/AiGatewayCompletion.md)
- [AiGatewayCompletionChoicesInner](docs/Model/AiGatewayCompletionChoicesInner.md)
- [AiGatewayCompletionRequest](docs/Model/AiGatewayCompletionRequest.md)
- [AiGatewayEmbeddingList](docs/Model/AiGatewayEmbeddingList.md)
- [AiGatewayEmbeddingListDataInner](docs/Model/AiGatewayEmbeddingListDataInner.md)
- [AiGatewayEmbeddingListUsage](docs/Model/AiGatewayEmbeddingListUsage.md)
- [AiGatewayEmbeddingRequest](docs/Model/AiGatewayEmbeddingRequest.md)
- [AiGatewayError](docs/Model/AiGatewayError.md)
- [AiGatewayErrorError](docs/Model/AiGatewayErrorError.md)
- [AiGatewayFile](docs/Model/AiGatewayFile.md)
- [AiGatewayFileDeleted](docs/Model/AiGatewayFileDeleted.md)
- [AiGatewayImageGenerationRequest](docs/Model/AiGatewayImageGenerationRequest.md)
- [AiGatewayImagesResponse](docs/Model/AiGatewayImagesResponse.md)
- [AiGatewayImagesResponseDataInner](docs/Model/AiGatewayImagesResponseDataInner.md)
- [AiGatewayModel](docs/Model/AiGatewayModel.md)
- [AiGatewayModelList](docs/Model/AiGatewayModelList.md)
- [AiGatewayResponse](docs/Model/AiGatewayResponse.md)
- [AiGatewayResponseCreateRequest](docs/Model/AiGatewayResponseCreateRequest.md)
- [AiGatewayResponseCreateRequestReasoning](docs/Model/AiGatewayResponseCreateRequestReasoning.md)
- [AiGatewayResponseDeleted](docs/Model/AiGatewayResponseDeleted.md)
- [AiGatewayResponseIncompleteDetails](docs/Model/AiGatewayResponseIncompleteDetails.md)
- [AiGatewayResponseUsage](docs/Model/AiGatewayResponseUsage.md)
- [AiGatewaySpeechRequest](docs/Model/AiGatewaySpeechRequest.md)
- [AiGatewayToolCall](docs/Model/AiGatewayToolCall.md)
- [AiGatewayToolCallFunction](docs/Model/AiGatewayToolCallFunction.md)
- [AiGatewayTranscription](docs/Model/AiGatewayTranscription.md)
- [AiGatewayUsage](docs/Model/AiGatewayUsage.md)
- [AiGatewayUsageCompletionTokensDetails](docs/Model/AiGatewayUsageCompletionTokensDetails.md)
- [AiGatewayUsagePromptTokensDetails](docs/Model/AiGatewayUsagePromptTokensDetails.md)
- [AiGatewayValidationError](docs/Model/AiGatewayValidationError.md)
- [AiKey](docs/Model/AiKey.md)
- [AiKeyCallsStatisticPoint](docs/Model/AiKeyCallsStatisticPoint.md)
- [AiKeyLimit](docs/Model/AiKeyLimit.md)
- [AiKeyTokenStatisticPoint](docs/Model/AiKeyTokenStatisticPoint.md)
- [AiProvider](docs/Model/AiProvider.md)
- [AiSolution](docs/Model/AiSolution.md)
- [AiSolutionAiKey](docs/Model/AiSolutionAiKey.md)
- [AiSolutionChatMessage](docs/Model/AiSolutionChatMessage.md)
- [AiSolutionChatReply](docs/Model/AiSolutionChatReply.md)
- [AiSolutionChatStatus](docs/Model/AiSolutionChatStatus.md)
- [AiSolutionConversation](docs/Model/AiSolutionConversation.md)
- [AiSolutionTelegramBot](docs/Model/AiSolutionTelegramBot.md)
- [AiSolutionType](docs/Model/AiSolutionType.md)
- [AiSolutionTypeRequirements](docs/Model/AiSolutionTypeRequirements.md)
- [App](docs/Model/App.md)
- [AppConfiguration](docs/Model/AppConfiguration.md)
- [AppDiskStatus](docs/Model/AppDiskStatus.md)
- [AppDomainsInner](docs/Model/AppDomainsInner.md)
- [AppProvider](docs/Model/AppProvider.md)
- [AppV2](docs/Model/AppV2.md)
- [AppV2Configuration](docs/Model/AppV2Configuration.md)
- [AppV2DiskStatus](docs/Model/AppV2DiskStatus.md)
- [AppV2DomainsInner](docs/Model/AppV2DomainsInner.md)
- [AppV2Provider](docs/Model/AppV2Provider.md)
- [ApproveTelegramPairing](docs/Model/ApproveTelegramPairing.md)
- [AppsPresets](docs/Model/AppsPresets.md)
- [AppsPresetsBackendPresetsInner](docs/Model/AppsPresetsBackendPresetsInner.md)
- [AppsPresetsFrontendPresetsInner](docs/Model/AppsPresetsFrontendPresetsInner.md)
- [AuthorizeUrl](docs/Model/AuthorizeUrl.md)
- [AutoBackup](docs/Model/AutoBackup.md)
- [AutoReplyIsDisabled](docs/Model/AutoReplyIsDisabled.md)
- [AutoReplyIsEnabled](docs/Model/AutoReplyIsEnabled.md)
- [AutoreplyIsDisabled](docs/Model/AutoreplyIsDisabled.md)
- [AutoreplyIsEnabled](docs/Model/AutoreplyIsEnabled.md)
- [AvailabilityZone](docs/Model/AvailabilityZone.md)
- [AvailableFrameworks](docs/Model/AvailableFrameworks.md)
- [AvailableFrameworksBackendFrameworksInner](docs/Model/AvailableFrameworksBackendFrameworksInner.md)
- [AvailableFrameworksFrontendFrameworksInner](docs/Model/AvailableFrameworksFrontendFrameworksInner.md)
- [AvailableNetwork](docs/Model/AvailableNetwork.md)
- [AvailableNetworksResponse](docs/Model/AvailableNetworksResponse.md)
- [AvailableStaticRoute](docs/Model/AvailableStaticRoute.md)
- [AvailableStaticRouteSubnetsInner](docs/Model/AvailableStaticRouteSubnetsInner.md)
- [AvailableStaticRoutesResponse](docs/Model/AvailableStaticRoutesResponse.md)
- [Backup](docs/Model/Backup.md)
- [BackupDownloadUrl](docs/Model/BackupDownloadUrl.md)
- [BackupDownloadUrlRequest](docs/Model/BackupDownloadUrlRequest.md)
- [Balancer](docs/Model/Balancer.md)
- [BalancerNetworksInner](docs/Model/BalancerNetworksInner.md)
- [BalancerNetworksInnerIpsInner](docs/Model/BalancerNetworksInnerIpsInner.md)
- [BaseError](docs/Model/BaseError.md)
- [BindFloatingIp](docs/Model/BindFloatingIp.md)
- [Bonus](docs/Model/Bonus.md)
- [Bot](docs/Model/Bot.md)
- [Branch](docs/Model/Branch.md)
- [Bucket](docs/Model/Bucket.md)
- [BucketDiskStats](docs/Model/BucketDiskStats.md)
- [BucketUser](docs/Model/BucketUser.md)
- [BucketWebsiteConfig](docs/Model/BucketWebsiteConfig.md)
- [BucketWebsiteConfigErrorPagesInner](docs/Model/BucketWebsiteConfigErrorPagesInner.md)
- [Certificate](docs/Model/Certificate.md)
- [CertificateTask](docs/Model/CertificateTask.md)
- [ChangeAgentModel](docs/Model/ChangeAgentModel.md)
- [Chat](docs/Model/Chat.md)
- [ChatFirstMessage](docs/Model/ChatFirstMessage.md)
- [ChatListMetrics](docs/Model/ChatListMetrics.md)
- [ChatMessage](docs/Model/ChatMessage.md)
- [ChatMessageFile](docs/Model/ChatMessageFile.md)
- [ChatsCsv](docs/Model/ChatsCsv.md)
- [CheckDomain200Response](docs/Model/CheckDomain200Response.md)
- [ClearCache](docs/Model/ClearCache.md)
- [Clickhouse](docs/Model/Clickhouse.md)
- [ClusterAction](docs/Model/ClusterAction.md)
- [ClusterEdit](docs/Model/ClusterEdit.md)
- [ClusterEditOidcProvider](docs/Model/ClusterEditOidcProvider.md)
- [ClusterIn](docs/Model/ClusterIn.md)
- [ClusterIn1](docs/Model/ClusterIn1.md)
- [ClusterInClusterNetworkCidr](docs/Model/ClusterInClusterNetworkCidr.md)
- [ClusterInConfiguration](docs/Model/ClusterInConfiguration.md)
- [ClusterInMaintenanceSlot](docs/Model/ClusterInMaintenanceSlot.md)
- [ClusterInOidcProvider](docs/Model/ClusterInOidcProvider.md)
- [ClusterOut](docs/Model/ClusterOut.md)
- [ClusterResponse](docs/Model/ClusterResponse.md)
- [ClusterVersionEdit](docs/Model/ClusterVersionEdit.md)
- [Clusterk8s](docs/Model/Clusterk8s.md)
- [ClustersResponse](docs/Model/ClustersResponse.md)
- [Commit](docs/Model/Commit.md)
- [ComponentsSchemasBaseError](docs/Model/ComponentsSchemasBaseError.md)
- [ComponentsSchemasMeta](docs/Model/ComponentsSchemasMeta.md)
- [ConfigAccess](docs/Model/ConfigAccess.md)
- [ConfigCache](docs/Model/ConfigCache.md)
- [ConfigCacheAlwaysOnline](docs/Model/ConfigCacheAlwaysOnline.md)
- [ConfigCacheBrowser](docs/Model/ConfigCacheBrowser.md)
- [ConfigCacheCdn](docs/Model/ConfigCacheCdn.md)
- [ConfigCacheCdnTtl](docs/Model/ConfigCacheCdnTtl.md)
- [ConfigCacheQueryArgs](docs/Model/ConfigCacheQueryArgs.md)
- [ConfigDelivery](docs/Model/ConfigDelivery.md)
- [ConfigDeliveryPackaging](docs/Model/ConfigDeliveryPackaging.md)
- [ConfigDeliveryPackagingMp4](docs/Model/ConfigDeliveryPackagingMp4.md)
- [ConfigDomains](docs/Model/ConfigDomains.md)
- [ConfigHttpHeaders](docs/Model/ConfigHttpHeaders.md)
- [ConfigHttpHeadersCors](docs/Model/ConfigHttpHeadersCors.md)
- [ConfigOrigin](docs/Model/ConfigOrigin.md)
- [ConfigOriginAws](docs/Model/ConfigOriginAws.md)
- [ConfigRobots](docs/Model/ConfigRobots.md)
- [ConfigSecurity](docs/Model/ConfigSecurity.md)
- [ConfigSecuritySecureToken](docs/Model/ConfigSecuritySecureToken.md)
- [ConnectAgentTool](docs/Model/ConnectAgentTool.md)
- [ConnectSkillItem](docs/Model/ConnectSkillItem.md)
- [ConnectSkills](docs/Model/ConnectSkills.md)
- [ConnectTelegram](docs/Model/ConnectTelegram.md)
- [ContainerRegistryPresetsInner](docs/Model/ContainerRegistryPresetsInner.md)
- [ContainerRegistryRepositoriesInner](docs/Model/ContainerRegistryRepositoriesInner.md)
- [ContainerRegistryRepositoriesTagsInner](docs/Model/ContainerRegistryRepositoriesTagsInner.md)
- [CreateAdmin](docs/Model/CreateAdmin.md)
- [CreateAgent](docs/Model/CreateAgent.md)
- [CreateAgent201Response](docs/Model/CreateAgent201Response.md)
- [CreateAgentBotTelegramBot201Response](docs/Model/CreateAgentBotTelegramBot201Response.md)
- [CreateAgentEntityLimit](docs/Model/CreateAgentEntityLimit.md)
- [CreateAgentEntityLimit201Response](docs/Model/CreateAgentEntityLimit201Response.md)
- [CreateAgentSkill201Response](docs/Model/CreateAgentSkill201Response.md)
- [CreateAgentTool201Response](docs/Model/CreateAgentTool201Response.md)
- [CreateAgentV2](docs/Model/CreateAgentV2.md)
- [CreateAiKey](docs/Model/CreateAiKey.md)
- [CreateAiKey201Response](docs/Model/CreateAiKey201Response.md)
- [CreateAiKeyLimit](docs/Model/CreateAiKeyLimit.md)
- [CreateAiKeyLimit201Response](docs/Model/CreateAiKeyLimit201Response.md)
- [CreateAiSolution](docs/Model/CreateAiSolution.md)
- [CreateAiSolution201Response](docs/Model/CreateAiSolution201Response.md)
- [CreateApp](docs/Model/CreateApp.md)
- [CreateApp201Response](docs/Model/CreateApp201Response.md)
- [CreateAppV2](docs/Model/CreateAppV2.md)
- [CreateAppV2201Response](docs/Model/CreateAppV2201Response.md)
- [CreateAppV2Configuration](docs/Model/CreateAppV2Configuration.md)
- [CreateAppV2Network](docs/Model/CreateAppV2Network.md)
- [CreateBalancer](docs/Model/CreateBalancer.md)
- [CreateBalancer200Response](docs/Model/CreateBalancer200Response.md)
- [CreateBalancerCertificates](docs/Model/CreateBalancerCertificates.md)
- [CreateBalancerRule200Response](docs/Model/CreateBalancerRule200Response.md)
- [CreateBot](docs/Model/CreateBot.md)
- [CreateCdnResource201Response](docs/Model/CreateCdnResource201Response.md)
- [CreateCluster](docs/Model/CreateCluster.md)
- [CreateClusterAdmin](docs/Model/CreateClusterAdmin.md)
- [CreateClusterBackupSchedule](docs/Model/CreateClusterBackupSchedule.md)
- [CreateClusterConfiguration](docs/Model/CreateClusterConfiguration.md)
- [CreateClusterDiskAutoscaling](docs/Model/CreateClusterDiskAutoscaling.md)
- [CreateClusterInstance](docs/Model/CreateClusterInstance.md)
- [CreateClusterMaintenanceSlot](docs/Model/CreateClusterMaintenanceSlot.md)
- [CreateCrispIntegration](docs/Model/CreateCrispIntegration.md)
- [CreateDatabaseBackup201Response](docs/Model/CreateDatabaseBackup201Response.md)
- [CreateDatabaseBackupDownloadUrl201Response](docs/Model/CreateDatabaseBackupDownloadUrl201Response.md)
- [CreateDatabaseCluster201Response](docs/Model/CreateDatabaseCluster201Response.md)
- [CreateDatabaseInstance201Response](docs/Model/CreateDatabaseInstance201Response.md)
- [CreateDatabaseS3Backup201Response](docs/Model/CreateDatabaseS3Backup201Response.md)
- [CreateDatabaseUser201Response](docs/Model/CreateDatabaseUser201Response.md)
- [CreateDbAutoBackups](docs/Model/CreateDbAutoBackups.md)
- [CreateDedicatedServer](docs/Model/CreateDedicatedServer.md)
- [CreateDedicatedServer201Response](docs/Model/CreateDedicatedServer201Response.md)
- [CreateDeploy201Response](docs/Model/CreateDeploy201Response.md)
- [CreateDeployRequest](docs/Model/CreateDeployRequest.md)
- [CreateDns](docs/Model/CreateDns.md)
- [CreateDnsV2](docs/Model/CreateDnsV2.md)
- [CreateDocument](docs/Model/CreateDocument.md)
- [CreateDomainDNSRecord201Response](docs/Model/CreateDomainDNSRecord201Response.md)
- [CreateDomainDNSRecordV2201Response](docs/Model/CreateDomainDNSRecordV2201Response.md)
- [CreateDomainMailbox201Response](docs/Model/CreateDomainMailbox201Response.md)
- [CreateDomainMailboxRequest](docs/Model/CreateDomainMailboxRequest.md)
- [CreateDomainMailboxV2201Response](docs/Model/CreateDomainMailboxV2201Response.md)
- [CreateDomainMailboxV2Request](docs/Model/CreateDomainMailboxV2Request.md)
- [CreateDomainRequest201Response](docs/Model/CreateDomainRequest201Response.md)
- [CreateFloatingIp](docs/Model/CreateFloatingIp.md)
- [CreateFloatingIp201Response](docs/Model/CreateFloatingIp201Response.md)
- [CreateHttpResource](docs/Model/CreateHttpResource.md)
- [CreateInstance](docs/Model/CreateInstance.md)
- [CreateJivoIntegration](docs/Model/CreateJivoIntegration.md)
- [CreateKey201Response](docs/Model/CreateKey201Response.md)
- [CreateKeyRequest](docs/Model/CreateKeyRequest.md)
- [CreateKnowledgebase](docs/Model/CreateKnowledgebase.md)
- [CreateKnowledgebase201Response](docs/Model/CreateKnowledgebase201Response.md)
- [CreateKnowledgebaseDocument201Response](docs/Model/CreateKnowledgebaseDocument201Response.md)
- [CreateMaxBot](docs/Model/CreateMaxBot.md)
- [CreateMultipleDomainMailboxes201Response](docs/Model/CreateMultipleDomainMailboxes201Response.md)
- [CreateMultipleDomainMailboxesRequest](docs/Model/CreateMultipleDomainMailboxesRequest.md)
- [CreateMultipleDomainMailboxesRequestMailboxesInner](docs/Model/CreateMultipleDomainMailboxesRequestMailboxesInner.md)
- [CreateMultipleDomainMailboxesV2201Response](docs/Model/CreateMultipleDomainMailboxesV2201Response.md)
- [CreateMultipleDomainMailboxesV2RequestInner](docs/Model/CreateMultipleDomainMailboxesV2RequestInner.md)
- [CreateNetworkDrive](docs/Model/CreateNetworkDrive.md)
- [CreateNetworkDrive201Response](docs/Model/CreateNetworkDrive201Response.md)
- [CreatePerson201Response](docs/Model/CreatePerson201Response.md)
- [CreateProject](docs/Model/CreateProject.md)
- [CreateProject201Response](docs/Model/CreateProject201Response.md)
- [CreateRule](docs/Model/CreateRule.md)
- [CreateS3Backup](docs/Model/CreateS3Backup.md)
- [CreateServer](docs/Model/CreateServer.md)
- [CreateServer201Response](docs/Model/CreateServer201Response.md)
- [CreateServerConfiguration](docs/Model/CreateServerConfiguration.md)
- [CreateServerDisk201Response](docs/Model/CreateServerDisk201Response.md)
- [CreateServerDiskBackup201Response](docs/Model/CreateServerDiskBackup201Response.md)
- [CreateServerDiskBackupDownloadUrl201Response](docs/Model/CreateServerDiskBackupDownloadUrl201Response.md)
- [CreateServerDiskBackupRequest](docs/Model/CreateServerDiskBackupRequest.md)
- [CreateServerDiskRequest](docs/Model/CreateServerDiskRequest.md)
- [CreateServerNetwork](docs/Model/CreateServerNetwork.md)
- [CreateSkill](docs/Model/CreateSkill.md)
- [CreateStorage201Response](docs/Model/CreateStorage201Response.md)
- [CreateStorageRequest](docs/Model/CreateStorageRequest.md)
- [CreateStorageRequestConfigurator](docs/Model/CreateStorageRequestConfigurator.md)
- [CreateTool](docs/Model/CreateTool.md)
- [CreateVPC201Response](docs/Model/CreateVPC201Response.md)
- [CreateVpc](docs/Model/CreateVpc.md)
- [CrispIntegration](docs/Model/CrispIntegration.md)
- [DailyDeduction](docs/Model/DailyDeduction.md)
- [DatabaseAdmin](docs/Model/DatabaseAdmin.md)
- [DatabaseAdminInstancesInner](docs/Model/DatabaseAdminInstancesInner.md)
- [DatabaseCluster](docs/Model/DatabaseCluster.md)
- [DatabaseClusterChildServicesInner](docs/Model/DatabaseClusterChildServicesInner.md)
- [DatabaseClusterDisk](docs/Model/DatabaseClusterDisk.md)
- [DatabaseClusterDiskAutoscaling](docs/Model/DatabaseClusterDiskAutoscaling.md)
- [DatabaseClusterDomainsInner](docs/Model/DatabaseClusterDomainsInner.md)
- [DatabaseClusterMaintenanceSlot](docs/Model/DatabaseClusterMaintenanceSlot.md)
- [DatabaseClusterNetworksInner](docs/Model/DatabaseClusterNetworksInner.md)
- [DatabaseClusterNetworksInnerIpsInner](docs/Model/DatabaseClusterNetworksInnerIpsInner.md)
- [DatabaseClusterParentServicesInner](docs/Model/DatabaseClusterParentServicesInner.md)
- [DatabaseClusterReplicaListInner](docs/Model/DatabaseClusterReplicaListInner.md)
- [DatabaseClusterReplicaListInnerDisk](docs/Model/DatabaseClusterReplicaListInnerDisk.md)
- [DatabaseConfigurator](docs/Model/DatabaseConfigurator.md)
- [DatabaseConfiguratorPrices](docs/Model/DatabaseConfiguratorPrices.md)
- [DatabaseConfiguratorRequirements](docs/Model/DatabaseConfiguratorRequirements.md)
- [DatabaseExtensions](docs/Model/DatabaseExtensions.md)
- [DatabaseInstance](docs/Model/DatabaseInstance.md)
- [DatabaseType](docs/Model/DatabaseType.md)
- [DatabaseTypeRequirements](docs/Model/DatabaseTypeRequirements.md)
- [Db](docs/Model/Db.md)
- [DbDiskStats](docs/Model/DbDiskStats.md)
- [DbExtension](docs/Model/DbExtension.md)
- [DbParametersByType](docs/Model/DbParametersByType.md)
- [DbPrivilegeGroup](docs/Model/DbPrivilegeGroup.md)
- [DbReplication](docs/Model/DbReplication.md)
- [DbType](docs/Model/DbType.md)
- [DbsCreateBackup](docs/Model/DbsCreateBackup.md)
- [DbsUpdateBackup](docs/Model/DbsUpdateBackup.md)
- [DedicatedServer](docs/Model/DedicatedServer.md)
- [DedicatedServerAdditionalService](docs/Model/DedicatedServerAdditionalService.md)
- [DedicatedServerPreset](docs/Model/DedicatedServerPreset.md)
- [DedicatedServerPresetCpu](docs/Model/DedicatedServerPresetCpu.md)
- [DedicatedServerPresetDisk](docs/Model/DedicatedServerPresetDisk.md)
- [DedicatedServerPresetMemory](docs/Model/DedicatedServerPresetMemory.md)
- [DeductionService](docs/Model/DeductionService.md)
- [DeductionServiceParentResource](docs/Model/DeductionServiceParentResource.md)
- [DeductionServiceProject](docs/Model/DeductionServiceProject.md)
- [DeductionTopUp](docs/Model/DeductionTopUp.md)
- [DeleteAgent](docs/Model/DeleteAgent.md)
- [DeleteBalancer200Response](docs/Model/DeleteBalancer200Response.md)
- [DeleteCluster200Response](docs/Model/DeleteCluster200Response.md)
- [DeleteCountriesFromAllowedList200Response](docs/Model/DeleteCountriesFromAllowedList200Response.md)
- [DeleteCountriesFromAllowedListRequest](docs/Model/DeleteCountriesFromAllowedListRequest.md)
- [DeleteDatabaseCluster200Response](docs/Model/DeleteDatabaseCluster200Response.md)
- [DeleteDatabaseCluster200ResponseDatabaseDelete](docs/Model/DeleteDatabaseCluster200ResponseDatabaseDelete.md)
- [DeleteIPsFromAllowedList200Response](docs/Model/DeleteIPsFromAllowedList200Response.md)
- [DeleteIPsFromAllowedListRequest](docs/Model/DeleteIPsFromAllowedListRequest.md)
- [DeleteServer200Response](docs/Model/DeleteServer200Response.md)
- [DeleteServerIPRequest](docs/Model/DeleteServerIPRequest.md)
- [DeleteServiceResponse](docs/Model/DeleteServiceResponse.md)
- [DeleteStorage200Response](docs/Model/DeleteStorage200Response.md)
- [Deploy](docs/Model/Deploy.md)
- [DeploySettingsInner](docs/Model/DeploySettingsInner.md)
- [DeployStatus](docs/Model/DeployStatus.md)
- [DnatIn](docs/Model/DnatIn.md)
- [DnatInLocal](docs/Model/DnatInLocal.md)
- [DnatInPublic](docs/Model/DnatInPublic.md)
- [DnatRuleOut](docs/Model/DnatRuleOut.md)
- [DnatRuleResponse](docs/Model/DnatRuleResponse.md)
- [DnatRulesResponse](docs/Model/DnatRulesResponse.md)
- [DnsRecord](docs/Model/DnsRecord.md)
- [DnsRecordData](docs/Model/DnsRecordData.md)
- [DnsRecordV2](docs/Model/DnsRecordV2.md)
- [DnsRecordV2Data](docs/Model/DnsRecordV2Data.md)
- [Document](docs/Model/Document.md)
- [DocumentStatusInfo](docs/Model/DocumentStatusInfo.md)
- [DocumentStatusInfoDetails](docs/Model/DocumentStatusInfoDetails.md)
- [Domain](docs/Model/Domain.md)
- [DomainAllowedBuyPeriodsInner](docs/Model/DomainAllowedBuyPeriodsInner.md)
- [DomainInfo](docs/Model/DomainInfo.md)
- [DomainNameServer](docs/Model/DomainNameServer.md)
- [DomainNameServerItemsInner](docs/Model/DomainNameServerItemsInner.md)
- [DomainPaymentPeriod](docs/Model/DomainPaymentPeriod.md)
- [DomainPrimeType](docs/Model/DomainPrimeType.md)
- [DomainProlong](docs/Model/DomainProlong.md)
- [DomainRegister](docs/Model/DomainRegister.md)
- [DomainRequest](docs/Model/DomainRequest.md)
- [DomainTransfer](docs/Model/DomainTransfer.md)
- [ErrorResponse](docs/Model/ErrorResponse.md)
- [ExportAgentChatsCsv200Response](docs/Model/ExportAgentChatsCsv200Response.md)
- [Finances](docs/Model/Finances.md)
- [FirewallGroup](docs/Model/FirewallGroup.md)
- [FirewallGroupInAPI](docs/Model/FirewallGroupInAPI.md)
- [FirewallGroupOutResponse](docs/Model/FirewallGroupOutResponse.md)
- [FirewallGroupResource](docs/Model/FirewallGroupResource.md)
- [FirewallGroupResourceOutResponse](docs/Model/FirewallGroupResourceOutResponse.md)
- [FirewallGroupResourcesOutResponse](docs/Model/FirewallGroupResourcesOutResponse.md)
- [FirewallGroupsOutResponse](docs/Model/FirewallGroupsOutResponse.md)
- [FirewallRule](docs/Model/FirewallRule.md)
- [FirewallRuleDirection](docs/Model/FirewallRuleDirection.md)
- [FirewallRuleInAPI](docs/Model/FirewallRuleInAPI.md)
- [FirewallRuleOutResponse](docs/Model/FirewallRuleOutResponse.md)
- [FirewallRuleProtocol](docs/Model/FirewallRuleProtocol.md)
- [FirewallRulesOutResponse](docs/Model/FirewallRulesOutResponse.md)
- [FloatingIp](docs/Model/FloatingIp.md)
- [ForwardIsDisabled](docs/Model/ForwardIsDisabled.md)
- [ForwardIsEnabled](docs/Model/ForwardIsEnabled.md)
- [ForwardingIncomingIsDisabled](docs/Model/ForwardingIncomingIsDisabled.md)
- [ForwardingIncomingIsEnabled](docs/Model/ForwardingIncomingIsEnabled.md)
- [ForwardingOutgoingIsDisabled](docs/Model/ForwardingOutgoingIsDisabled.md)
- [ForwardingOutgoingIsEnabled](docs/Model/ForwardingOutgoingIsEnabled.md)
- [Frameworks](docs/Model/Frameworks.md)
- [Free](docs/Model/Free.md)
- [GcScanOut](docs/Model/GcScanOut.md)
- [GcScansListResponse](docs/Model/GcScansListResponse.md)
- [GetAccountDeductions200Response](docs/Model/GetAccountDeductions200Response.md)
- [GetAccountDeductions200ResponseMeta](docs/Model/GetAccountDeductions200ResponseMeta.md)
- [GetAccountDeductions403Response](docs/Model/GetAccountDeductions403Response.md)
- [GetAccountStatus200Response](docs/Model/GetAccountStatus200Response.md)
- [GetAgentBotMaxBots200Response](docs/Model/GetAgentBotMaxBots200Response.md)
- [GetAgentBotMaxBots200ResponseMeta](docs/Model/GetAgentBotMaxBots200ResponseMeta.md)
- [GetAgentBotMaxBotsByAgent200Response](docs/Model/GetAgentBotMaxBotsByAgent200Response.md)
- [GetAgentBotMaxBotsByAgent200ResponseMeta](docs/Model/GetAgentBotMaxBotsByAgent200ResponseMeta.md)
- [GetAgentBotTelegramBots200Response](docs/Model/GetAgentBotTelegramBots200Response.md)
- [GetAgentBotTelegramBots200ResponseMeta](docs/Model/GetAgentBotTelegramBots200ResponseMeta.md)
- [GetAgentBotTelegramBotsByAgent200Response](docs/Model/GetAgentBotTelegramBotsByAgent200Response.md)
- [GetAgentBotTelegramBotsByAgent200ResponseMeta](docs/Model/GetAgentBotTelegramBotsByAgent200ResponseMeta.md)
- [GetAgentChatList200Response](docs/Model/GetAgentChatList200Response.md)
- [GetAgentChatList200ResponseMeta](docs/Model/GetAgentChatList200ResponseMeta.md)
- [GetAgentChatMessages200Response](docs/Model/GetAgentChatMessages200Response.md)
- [GetAgentChatMessages200ResponseMeta](docs/Model/GetAgentChatMessages200ResponseMeta.md)
- [GetAgentEntityLimits200Response](docs/Model/GetAgentEntityLimits200Response.md)
- [GetAgentEntityLimits200ResponseMeta](docs/Model/GetAgentEntityLimits200ResponseMeta.md)
- [GetAgentIntegrationCrisp200Response](docs/Model/GetAgentIntegrationCrisp200Response.md)
- [GetAgentIntegrationJivo200Response](docs/Model/GetAgentIntegrationJivo200Response.md)
- [GetAgentSkill200Response](docs/Model/GetAgentSkill200Response.md)
- [GetAgentSkillCatalog200Response](docs/Model/GetAgentSkillCatalog200Response.md)
- [GetAgentSkillCatalog200ResponseMeta](docs/Model/GetAgentSkillCatalog200ResponseMeta.md)
- [GetAgentSkillLibrary200Response](docs/Model/GetAgentSkillLibrary200Response.md)
- [GetAgentSkillLibrary200ResponseMeta](docs/Model/GetAgentSkillLibrary200ResponseMeta.md)
- [GetAgentSkillVersion200Response](docs/Model/GetAgentSkillVersion200Response.md)
- [GetAgentSkillVersions200Response](docs/Model/GetAgentSkillVersions200Response.md)
- [GetAgentSkillVersions200ResponseMeta](docs/Model/GetAgentSkillVersions200ResponseMeta.md)
- [GetAgentSkillsForAgent200Response](docs/Model/GetAgentSkillsForAgent200Response.md)
- [GetAgentSkillsForAgent200ResponseMeta](docs/Model/GetAgentSkillsForAgent200ResponseMeta.md)
- [GetAgentStatistics200Response](docs/Model/GetAgentStatistics200Response.md)
- [GetAgentStatistics200ResponseMeta](docs/Model/GetAgentStatistics200ResponseMeta.md)
- [GetAgentToolTemplatePrices200Response](docs/Model/GetAgentToolTemplatePrices200Response.md)
- [GetAgentToolTemplates200Response](docs/Model/GetAgentToolTemplates200Response.md)
- [GetAgentToolTemplates200ResponseMeta](docs/Model/GetAgentToolTemplates200ResponseMeta.md)
- [GetAgentTools200Response](docs/Model/GetAgentTools200Response.md)
- [GetAgentTools200ResponseMeta](docs/Model/GetAgentTools200ResponseMeta.md)
- [GetAgentToolsByAgent200Response](docs/Model/GetAgentToolsByAgent200Response.md)
- [GetAgentToolsByAgent200ResponseMeta](docs/Model/GetAgentToolsByAgent200ResponseMeta.md)
- [GetAgentV3200Response](docs/Model/GetAgentV3200Response.md)
- [GetAgents200Response](docs/Model/GetAgents200Response.md)
- [GetAgents200ResponseMeta](docs/Model/GetAgents200ResponseMeta.md)
- [GetAgentsTokenPackages200Response](docs/Model/GetAgentsTokenPackages200Response.md)
- [GetAgentsTokenPackages200ResponseMeta](docs/Model/GetAgentsTokenPackages200ResponseMeta.md)
- [GetAgentsV3200Response](docs/Model/GetAgentsV3200Response.md)
- [GetAiKeyCallsStatistic200Response](docs/Model/GetAiKeyCallsStatistic200Response.md)
- [GetAiKeyLimits200Response](docs/Model/GetAiKeyLimits200Response.md)
- [GetAiKeyLimits200ResponseMeta](docs/Model/GetAiKeyLimits200ResponseMeta.md)
- [GetAiKeyModelsStatistic200Response](docs/Model/GetAiKeyModelsStatistic200Response.md)
- [GetAiKeyModelsStatistic200ResponseMeta](docs/Model/GetAiKeyModelsStatistic200ResponseMeta.md)
- [GetAiKeyTokenUsageStatistic200Response](docs/Model/GetAiKeyTokenUsageStatistic200Response.md)
- [GetAiKeyTokenUsageStatistic200ResponseMeta](docs/Model/GetAiKeyTokenUsageStatistic200ResponseMeta.md)
- [GetAiKeys200Response](docs/Model/GetAiKeys200Response.md)
- [GetAiKeys200ResponseMeta](docs/Model/GetAiKeys200ResponseMeta.md)
- [GetAiModelParameters200Response](docs/Model/GetAiModelParameters200Response.md)
- [GetAiModelParameters200ResponseMeta](docs/Model/GetAiModelParameters200ResponseMeta.md)
- [GetAiModelTokenPackages200Response](docs/Model/GetAiModelTokenPackages200Response.md)
- [GetAiModelTokenPackages200ResponseMeta](docs/Model/GetAiModelTokenPackages200ResponseMeta.md)
- [GetAiProvider200Response](docs/Model/GetAiProvider200Response.md)
- [GetAiProviders200Response](docs/Model/GetAiProviders200Response.md)
- [GetAiProviders200ResponseMeta](docs/Model/GetAiProviders200ResponseMeta.md)
- [GetAiSolutionChatStatus200Response](docs/Model/GetAiSolutionChatStatus200Response.md)
- [GetAiSolutionMainChatHistory200Response](docs/Model/GetAiSolutionMainChatHistory200Response.md)
- [GetAllMailboxesV2200Response](docs/Model/GetAllMailboxesV2200Response.md)
- [GetAllProjectResources200Response](docs/Model/GetAllProjectResources200Response.md)
- [GetAppDeploys200Response](docs/Model/GetAppDeploys200Response.md)
- [GetAppLogs200Response](docs/Model/GetAppLogs200Response.md)
- [GetApps200Response](docs/Model/GetApps200Response.md)
- [GetAuthAccessSettings200Response](docs/Model/GetAuthAccessSettings200Response.md)
- [GetAuthAccessSettings200ResponseWhiteList](docs/Model/GetAuthAccessSettings200ResponseWhiteList.md)
- [GetBalancerIPs200Response](docs/Model/GetBalancerIPs200Response.md)
- [GetBalancerRules200Response](docs/Model/GetBalancerRules200Response.md)
- [GetBalancers200Response](docs/Model/GetBalancers200Response.md)
- [GetBalancersPresets200Response](docs/Model/GetBalancersPresets200Response.md)
- [GetBranches200Response](docs/Model/GetBranches200Response.md)
- [GetCdnCertificateTasks200Response](docs/Model/GetCdnCertificateTasks200Response.md)
- [GetCdnCertificates200Response](docs/Model/GetCdnCertificates200Response.md)
- [GetCdnOriginNodes200Response](docs/Model/GetCdnOriginNodes200Response.md)
- [GetCdnPresets200Response](docs/Model/GetCdnPresets200Response.md)
- [GetCdnResourceConfiguration200Response](docs/Model/GetCdnResourceConfiguration200Response.md)
- [GetCdnResourceNodes200Response](docs/Model/GetCdnResourceNodes200Response.md)
- [GetCdnResourceStatistics200Response](docs/Model/GetCdnResourceStatistics200Response.md)
- [GetCdnResources200Response](docs/Model/GetCdnResources200Response.md)
- [GetCommits200Response](docs/Model/GetCommits200Response.md)
- [GetConfigurators200Response](docs/Model/GetConfigurators200Response.md)
- [GetCountries200Response](docs/Model/GetCountries200Response.md)
- [GetDatabaseAutoBackupsSettings200Response](docs/Model/GetDatabaseAutoBackupsSettings200Response.md)
- [GetDatabaseBackup200Response](docs/Model/GetDatabaseBackup200Response.md)
- [GetDatabaseBackups200Response](docs/Model/GetDatabaseBackups200Response.md)
- [GetDatabaseClusterReplicas200Response](docs/Model/GetDatabaseClusterReplicas200Response.md)
- [GetDatabaseClusterTypes200Response](docs/Model/GetDatabaseClusterTypes200Response.md)
- [GetDatabaseClusters200Response](docs/Model/GetDatabaseClusters200Response.md)
- [GetDatabaseConfigurators200Response](docs/Model/GetDatabaseConfigurators200Response.md)
- [GetDatabaseDefaultParameters200Response](docs/Model/GetDatabaseDefaultParameters200Response.md)
- [GetDatabaseDefaultParameters200ResponseConfigParams](docs/Model/GetDatabaseDefaultParameters200ResponseConfigParams.md)
- [GetDatabaseInstances200Response](docs/Model/GetDatabaseInstances200Response.md)
- [GetDatabasePreset200Response](docs/Model/GetDatabasePreset200Response.md)
- [GetDatabasePrivileges200Response](docs/Model/GetDatabasePrivileges200Response.md)
- [GetDatabaseS3Backups200Response](docs/Model/GetDatabaseS3Backups200Response.md)
- [GetDatabaseUsers200Response](docs/Model/GetDatabaseUsers200Response.md)
- [GetDatabasesPresets200Response](docs/Model/GetDatabasesPresets200Response.md)
- [GetDedicatedServerPresetAdditionalServices200Response](docs/Model/GetDedicatedServerPresetAdditionalServices200Response.md)
- [GetDedicatedServers200Response](docs/Model/GetDedicatedServers200Response.md)
- [GetDedicatedServersPresets200Response](docs/Model/GetDedicatedServersPresets200Response.md)
- [GetDeployLogs200Response](docs/Model/GetDeployLogs200Response.md)
- [GetDeploySettings200Response](docs/Model/GetDeploySettings200Response.md)
- [GetDomain200Response](docs/Model/GetDomain200Response.md)
- [GetDomainDNSRecords200Response](docs/Model/GetDomainDNSRecords200Response.md)
- [GetDomainDNSRecordsV2200Response](docs/Model/GetDomainDNSRecordsV2200Response.md)
- [GetDomainMailInfo200Response](docs/Model/GetDomainMailInfo200Response.md)
- [GetDomainNameServers200Response](docs/Model/GetDomainNameServers200Response.md)
- [GetDomainRequests200Response](docs/Model/GetDomainRequests200Response.md)
- [GetDomains200Response](docs/Model/GetDomains200Response.md)
- [GetFinances200Response](docs/Model/GetFinances200Response.md)
- [GetFinances400Response](docs/Model/GetFinances400Response.md)
- [GetFinances401Response](docs/Model/GetFinances401Response.md)
- [GetFinances429Response](docs/Model/GetFinances429Response.md)
- [GetFinances500Response](docs/Model/GetFinances500Response.md)
- [GetFloatingIps200Response](docs/Model/GetFloatingIps200Response.md)
- [GetImage404Response](docs/Model/GetImage404Response.md)
- [GetKey200Response](docs/Model/GetKey200Response.md)
- [GetKeys200Response](docs/Model/GetKeys200Response.md)
- [GetKnowledgebaseDocumentsV2200Response](docs/Model/GetKnowledgebaseDocumentsV2200Response.md)
- [GetKnowledgebaseDocumentsV2200ResponseMeta](docs/Model/GetKnowledgebaseDocumentsV2200ResponseMeta.md)
- [GetKnowledgebaseV3200Response](docs/Model/GetKnowledgebaseV3200Response.md)
- [GetKnowledgebases200Response](docs/Model/GetKnowledgebases200Response.md)
- [GetKnowledgebasesTokenPackages200Response](docs/Model/GetKnowledgebasesTokenPackages200Response.md)
- [GetKnowledgebasesTokenPackages200ResponseMeta](docs/Model/GetKnowledgebasesTokenPackages200ResponseMeta.md)
- [GetKnowledgebasesV2200Response](docs/Model/GetKnowledgebasesV2200Response.md)
- [GetKnowledgebasesV3200Response](docs/Model/GetKnowledgebasesV3200Response.md)
- [GetKnowledgebasesV3200ResponseMeta](docs/Model/GetKnowledgebasesV3200ResponseMeta.md)
- [GetLocations200Response](docs/Model/GetLocations200Response.md)
- [GetMailboxes200Response](docs/Model/GetMailboxes200Response.md)
- [GetModels200Response](docs/Model/GetModels200Response.md)
- [GetModelsV3200Response](docs/Model/GetModelsV3200Response.md)
- [GetModelsV3200ResponseMeta](docs/Model/GetModelsV3200ResponseMeta.md)
- [GetNetworkDrives200Response](docs/Model/GetNetworkDrives200Response.md)
- [GetNetworkDrivesAvailableResources200Response](docs/Model/GetNetworkDrivesAvailableResources200Response.md)
- [GetNetworkDrivesPresets200Response](docs/Model/GetNetworkDrivesPresets200Response.md)
- [GetNotificationSettings200Response](docs/Model/GetNotificationSettings200Response.md)
- [GetOsList200Response](docs/Model/GetOsList200Response.md)
- [GetPersons200Response](docs/Model/GetPersons200Response.md)
- [GetProjectBalancers200Response](docs/Model/GetProjectBalancers200Response.md)
- [GetProjectClusters200Response](docs/Model/GetProjectClusters200Response.md)
- [GetProjectDatabases200Response](docs/Model/GetProjectDatabases200Response.md)
- [GetProjectDedicatedServers200Response](docs/Model/GetProjectDedicatedServers200Response.md)
- [GetProjectServers200Response](docs/Model/GetProjectServers200Response.md)
- [GetProjectStorages200Response](docs/Model/GetProjectStorages200Response.md)
- [GetProjects200Response](docs/Model/GetProjects200Response.md)
- [GetProviders200Response](docs/Model/GetProviders200Response.md)
- [GetRepositories200Response](docs/Model/GetRepositories200Response.md)
- [GetRestorePoint200Response](docs/Model/GetRestorePoint200Response.md)
- [GetRestorePoints200Response](docs/Model/GetRestorePoints200Response.md)
- [GetServerDiskBackup200Response](docs/Model/GetServerDiskBackup200Response.md)
- [GetServerDiskBackups200Response](docs/Model/GetServerDiskBackups200Response.md)
- [GetServerDisks200Response](docs/Model/GetServerDisks200Response.md)
- [GetServerIPs200Response](docs/Model/GetServerIPs200Response.md)
- [GetServerLogs200Response](docs/Model/GetServerLogs200Response.md)
- [GetServerStatistics200Response](docs/Model/GetServerStatistics200Response.md)
- [GetServerStatistics200ResponseCpuInner](docs/Model/GetServerStatistics200ResponseCpuInner.md)
- [GetServerStatistics200ResponseDiskInner](docs/Model/GetServerStatistics200ResponseDiskInner.md)
- [GetServerStatistics200ResponseNetworkTrafficInner](docs/Model/GetServerStatistics200ResponseNetworkTrafficInner.md)
- [GetServerStatistics200ResponseRamInner](docs/Model/GetServerStatistics200ResponseRamInner.md)
- [GetServerStatisticsNew200Response](docs/Model/GetServerStatisticsNew200Response.md)
- [GetServers200Response](docs/Model/GetServers200Response.md)
- [GetServersPresets200Response](docs/Model/GetServersPresets200Response.md)
- [GetServicePrices200Response](docs/Model/GetServicePrices200Response.md)
- [GetServicePrices200ResponseMeta](docs/Model/GetServicePrices200ResponseMeta.md)
- [GetSoftware200Response](docs/Model/GetSoftware200Response.md)
- [GetStorageSubdomains200Response](docs/Model/GetStorageSubdomains200Response.md)
- [GetStorageTransferStatus200Response](docs/Model/GetStorageTransferStatus200Response.md)
- [GetStorageUsers200Response](docs/Model/GetStorageUsers200Response.md)
- [GetStoragesPresets200Response](docs/Model/GetStoragesPresets200Response.md)
- [GetTLD200Response](docs/Model/GetTLD200Response.md)
- [GetTLDs200Response](docs/Model/GetTLDs200Response.md)
- [GetVPCPorts200Response](docs/Model/GetVPCPorts200Response.md)
- [GetVPCServices200Response](docs/Model/GetVPCServices200Response.md)
- [GetVPCs200Response](docs/Model/GetVPCs200Response.md)
- [HttpResource](docs/Model/HttpResource.md)
- [HttpResourceConfig](docs/Model/HttpResourceConfig.md)
- [Image](docs/Model/Image.md)
- [ImageDownload](docs/Model/ImageDownload.md)
- [ImageDownloadResponse](docs/Model/ImageDownloadResponse.md)
- [ImageDownloadsResponse](docs/Model/ImageDownloadsResponse.md)
- [ImageInAPI](docs/Model/ImageInAPI.md)
- [ImageOutResponse](docs/Model/ImageOutResponse.md)
- [ImageStatus](docs/Model/ImageStatus.md)
- [ImageUpdateAPI](docs/Model/ImageUpdateAPI.md)
- [ImageUploadResponse](docs/Model/ImageUploadResponse.md)
- [ImageUploadUrlOut](docs/Model/ImageUploadUrlOut.md)
- [ImageUrlAuth](docs/Model/ImageUrlAuth.md)
- [ImageUrlIn](docs/Model/ImageUrlIn.md)
- [ImagesOutResponse](docs/Model/ImagesOutResponse.md)
- [IncreaseNodes](docs/Model/IncreaseNodes.md)
- [IndexingSchedule](docs/Model/IndexingSchedule.md)
- [InfoServicePrice](docs/Model/InfoServicePrice.md)
- [InitializeParams](docs/Model/InitializeParams.md)
- [InitializeParamsClientInfo](docs/Model/InitializeParamsClientInfo.md)
- [InitializeResult](docs/Model/InitializeResult.md)
- [InitializeResultServerInfo](docs/Model/InitializeResultServerInfo.md)
- [InstallAgentSkillFromCatalog200Response](docs/Model/InstallAgentSkillFromCatalog200Response.md)
- [InstallAgentSkillFromCatalog200ResponseMeta](docs/Model/InstallAgentSkillFromCatalog200ResponseMeta.md)
- [InstallAndConnectAgentSkill200Response](docs/Model/InstallAndConnectAgentSkill200Response.md)
- [InstallAndConnectSkill](docs/Model/InstallAndConnectSkill.md)
- [InstallTool](docs/Model/InstallTool.md)
- [Invoice](docs/Model/Invoice.md)
- [Ip](docs/Model/Ip.md)
- [IssueCertificate](docs/Model/IssueCertificate.md)
- [JivoIntegration](docs/Model/JivoIntegration.md)
- [JsonRpcError](docs/Model/JsonRpcError.md)
- [JsonRpcErrorResponse](docs/Model/JsonRpcErrorResponse.md)
- [JsonRpcNotification](docs/Model/JsonRpcNotification.md)
- [JsonRpcRequest](docs/Model/JsonRpcRequest.md)
- [JsonRpcResultResponse](docs/Model/JsonRpcResultResponse.md)
- [K8SVersionsResponse](docs/Model/K8SVersionsResponse.md)
- [Kafka](docs/Model/Kafka.md)
- [KafkaConfigParameters](docs/Model/KafkaConfigParameters.md)
- [Knowledgebase](docs/Model/Knowledgebase.md)
- [KnowledgebaseAddTokenPackage](docs/Model/KnowledgebaseAddTokenPackage.md)
- [KnowledgebaseV2](docs/Model/KnowledgebaseV2.md)
- [KnowledgebaseV3](docs/Model/KnowledgebaseV3.md)
- [LinkKnowledgebase](docs/Model/LinkKnowledgebase.md)
- [ListAiSolutionConversations200Response](docs/Model/ListAiSolutionConversations200Response.md)
- [ListAiSolutionTelegramBots200Response](docs/Model/ListAiSolutionTelegramBots200Response.md)
- [ListAiSolutionTypes200Response](docs/Model/ListAiSolutionTypes200Response.md)
- [ListAiSolutions200Response](docs/Model/ListAiSolutions200Response.md)
- [Location](docs/Model/Location.md)
- [LocationDto](docs/Model/LocationDto.md)
- [Mailbox](docs/Model/Mailbox.md)
- [MailboxAutoReply](docs/Model/MailboxAutoReply.md)
- [MailboxForwardingIncoming](docs/Model/MailboxForwardingIncoming.md)
- [MailboxForwardingOutgoing](docs/Model/MailboxForwardingOutgoing.md)
- [MailboxResponse](docs/Model/MailboxResponse.md)
- [MailboxSpamFilter](docs/Model/MailboxSpamFilter.md)
- [MailboxV2](docs/Model/MailboxV2.md)
- [MailboxesBatchV2](docs/Model/MailboxesBatchV2.md)
- [MasterPresetOutApi](docs/Model/MasterPresetOutApi.md)
- [Meta](docs/Model/Meta.md)
- [Meta1](docs/Model/Meta1.md)
- [Meta2](docs/Model/Meta2.md)
- [Model](docs/Model/Model.md)
- [ModelBatch](docs/Model/ModelBatch.md)
- [ModelParamInfo](docs/Model/ModelParamInfo.md)
- [ModelParameter](docs/Model/ModelParameter.md)
- [ModelPriceTier](docs/Model/ModelPriceTier.md)
- [ModelUse](docs/Model/ModelUse.md)
- [ModelV3](docs/Model/ModelV3.md)
- [Mongodb](docs/Model/Mongodb.md)
- [MountNetworkDrive](docs/Model/MountNetworkDrive.md)
- [Mysql](docs/Model/Mysql.md)
- [NatIn](docs/Model/NatIn.md)
- [Network](docs/Model/Network.md)
- [NetworkDrive](docs/Model/NetworkDrive.md)
- [NetworkDriveAvailableResource](docs/Model/NetworkDriveAvailableResource.md)
- [NetworkDrivePreset](docs/Model/NetworkDrivePreset.md)
- [NetworkDrivePresetRead](docs/Model/NetworkDrivePresetRead.md)
- [NetworkDrivePresetWrite](docs/Model/NetworkDrivePresetWrite.md)
- [NetworkDriveServiceListInner](docs/Model/NetworkDriveServiceListInner.md)
- [NetworkDriversResponse](docs/Model/NetworkDriversResponse.md)
- [NetworkEdit](docs/Model/NetworkEdit.md)
- [NetworkIn](docs/Model/NetworkIn.md)
- [NetworkOut](docs/Model/NetworkOut.md)
- [NetworkResponse](docs/Model/NetworkResponse.md)
- [NetworksResponse](docs/Model/NetworksResponse.md)
- [NodeGroupIn](docs/Model/NodeGroupIn.md)
- [NodeGroupInConfiguration](docs/Model/NodeGroupInConfiguration.md)
- [NodeGroupOut](docs/Model/NodeGroupOut.md)
- [NodeGroupResponse](docs/Model/NodeGroupResponse.md)
- [NodeGroupsResponse](docs/Model/NodeGroupsResponse.md)
- [NodeOut](docs/Model/NodeOut.md)
- [NodesResponse](docs/Model/NodesResponse.md)
- [NotificationSetting](docs/Model/NotificationSetting.md)
- [NotificationSettingChannel](docs/Model/NotificationSettingChannel.md)
- [NotificationSettingChannels](docs/Model/NotificationSettingChannels.md)
- [NotificationSettingType](docs/Model/NotificationSettingType.md)
- [OS](docs/Model/OS.md)
- [Opensearch](docs/Model/Opensearch.md)
- [Org](docs/Model/Org.md)
- [OriginNode](docs/Model/OriginNode.md)
- [OriginServer](docs/Model/OriginServer.md)
- [OutgoingIsDisabled](docs/Model/OutgoingIsDisabled.md)
- [OutgoingIsEnabled](docs/Model/OutgoingIsEnabled.md)
- [PerformActionOnBackupRequest](docs/Model/PerformActionOnBackupRequest.md)
- [PerformActionOnServerRequest](docs/Model/PerformActionOnServerRequest.md)
- [Person](docs/Model/Person.md)
- [Person2](docs/Model/Person2.md)
- [Policy](docs/Model/Policy.md)
- [Postgres](docs/Model/Postgres.md)
- [Postgresql](docs/Model/Postgresql.md)
- [PreloadCache](docs/Model/PreloadCache.md)
- [Preset](docs/Model/Preset.md)
- [PresetsBalancer](docs/Model/PresetsBalancer.md)
- [PresetsDbs](docs/Model/PresetsDbs.md)
- [PresetsResponse](docs/Model/PresetsResponse.md)
- [PresetsStorage](docs/Model/PresetsStorage.md)
- [Project](docs/Model/Project.md)
- [ProjectResource](docs/Model/ProjectResource.md)
- [PropertiesMysql](docs/Model/PropertiesMysql.md)
- [PropertiesValkey](docs/Model/PropertiesValkey.md)
- [Provider](docs/Model/Provider.md)
- [Providers](docs/Model/Providers.md)
- [Rabbitmq](docs/Model/Rabbitmq.md)
- [ReduceNodes](docs/Model/ReduceNodes.md)
- [RegenerateAiSolutionAiKey200Response](docs/Model/RegenerateAiSolutionAiKey200Response.md)
- [RegistriesResponse](docs/Model/RegistriesResponse.md)
- [RegistryEdit](docs/Model/RegistryEdit.md)
- [RegistryIn](docs/Model/RegistryIn.md)
- [RegistryInConfiguration](docs/Model/RegistryInConfiguration.md)
- [RegistryOut](docs/Model/RegistryOut.md)
- [RegistryOutDiskStats](docs/Model/RegistryOutDiskStats.md)
- [RegistryResponse](docs/Model/RegistryResponse.md)
- [RemoveCountries](docs/Model/RemoveCountries.md)
- [RemoveIps](docs/Model/RemoveIps.md)
- [Replica](docs/Model/Replica.md)
- [ReplicaDisk](docs/Model/ReplicaDisk.md)
- [RepositoriesResponse](docs/Model/RepositoriesResponse.md)
- [RepositoriesTagsResponse](docs/Model/RepositoriesTagsResponse.md)
- [Repository](docs/Model/Repository.md)
- [ResetAiSolutionChat](docs/Model/ResetAiSolutionChat.md)
- [ResetAiSolutionChat200Response](docs/Model/ResetAiSolutionChat200Response.md)
- [Resource](docs/Model/Resource.md)
- [ResourceTransfer](docs/Model/ResourceTransfer.md)
- [ResourceType](docs/Model/ResourceType.md)
- [ResourcesListResult](docs/Model/ResourcesListResult.md)
- [ResourcesReadParams](docs/Model/ResourcesReadParams.md)
- [ResourcesReadResult](docs/Model/ResourcesReadResult.md)
- [ResourcesReadResultContentsInner](docs/Model/ResourcesReadResultContentsInner.md)
- [RestorePoint](docs/Model/RestorePoint.md)
- [RetentionRuleIn](docs/Model/RetentionRuleIn.md)
- [RetentionRuleOut](docs/Model/RetentionRuleOut.md)
- [RetentionRulePeriod](docs/Model/RetentionRulePeriod.md)
- [RetentionRulesListResponse](docs/Model/RetentionRulesListResponse.md)
- [RetentionRulesResponse](docs/Model/RetentionRulesResponse.md)
- [RetrievalMode](docs/Model/RetrievalMode.md)
- [RetrievalModeRef](docs/Model/RetrievalModeRef.md)
- [RouterEdit](docs/Model/RouterEdit.md)
- [RouterIn](docs/Model/RouterIn.md)
- [RouterInIpsInner](docs/Model/RouterInIpsInner.md)
- [RouterInIpsInnerNat](docs/Model/RouterInIpsInnerNat.md)
- [RouterInNetworksInner](docs/Model/RouterInNetworksInner.md)
- [RouterInParentService](docs/Model/RouterInParentService.md)
- [RouterNetworkMeta](docs/Model/RouterNetworkMeta.md)
- [RouterNetworkMetaDhcp](docs/Model/RouterNetworkMetaDhcp.md)
- [RouterOut](docs/Model/RouterOut.md)
- [RouterOutIpsInner](docs/Model/RouterOutIpsInner.md)
- [RouterOutIpsInnerNat](docs/Model/RouterOutIpsInnerNat.md)
- [RouterOutNodesInner](docs/Model/RouterOutNodesInner.md)
- [RouterOutParentServicesInner](docs/Model/RouterOutParentServicesInner.md)
- [RouterPreset](docs/Model/RouterPreset.md)
- [RouterPresetsResponse](docs/Model/RouterPresetsResponse.md)
- [RouterResponse](docs/Model/RouterResponse.md)
- [RouterStatistic](docs/Model/RouterStatistic.md)
- [RouterStatisticListInner](docs/Model/RouterStatisticListInner.md)
- [RouterStatisticMeta](docs/Model/RouterStatisticMeta.md)
- [RouterStatisticsResponse](docs/Model/RouterStatisticsResponse.md)
- [RoutersResponse](docs/Model/RoutersResponse.md)
- [Rule](docs/Model/Rule.md)
- [S3Backup](docs/Model/S3Backup.md)
- [S3Subdomain](docs/Model/S3Subdomain.md)
- [SchemasBaseError](docs/Model/SchemasBaseError.md)
- [SchemasMeta](docs/Model/SchemasMeta.md)
- [SchemasPresetsResponse](docs/Model/SchemasPresetsResponse.md)
- [SendAiSolutionMessage](docs/Model/SendAiSolutionMessage.md)
- [SendAiSolutionMessage200Response](docs/Model/SendAiSolutionMessage200Response.md)
- [ServerBackup](docs/Model/ServerBackup.md)
- [ServerBackupDownloadUrl](docs/Model/ServerBackupDownloadUrl.md)
- [ServerBackupDownloadUrlRequest](docs/Model/ServerBackupDownloadUrlRequest.md)
- [ServerDisk](docs/Model/ServerDisk.md)
- [ServerIp](docs/Model/ServerIp.md)
- [ServerLog](docs/Model/ServerLog.md)
- [ServersConfigurator](docs/Model/ServersConfigurator.md)
- [ServersConfiguratorRequirements](docs/Model/ServersConfiguratorRequirements.md)
- [ServersOs](docs/Model/ServersOs.md)
- [ServersOsRequirements](docs/Model/ServersOsRequirements.md)
- [ServersPreset](docs/Model/ServersPreset.md)
- [ServersSoftware](docs/Model/ServersSoftware.md)
- [ServersSoftwareRequirements](docs/Model/ServersSoftwareRequirements.md)
- [ServersStatistics](docs/Model/ServersStatistics.md)
- [ServersStatisticsListInner](docs/Model/ServersStatisticsListInner.md)
- [ServersStatisticsMeta](docs/Model/ServersStatisticsMeta.md)
- [ServiceCostType](docs/Model/ServiceCostType.md)
- [ServicePrice](docs/Model/ServicePrice.md)
- [ServicePriceConfiguration](docs/Model/ServicePriceConfiguration.md)
- [ServicePriceType](docs/Model/ServicePriceType.md)
- [ServiceServicePrice](docs/Model/ServiceServicePrice.md)
- [ServiceServicePriceNodeGroupsInner](docs/Model/ServiceServicePriceNodeGroupsInner.md)
- [SetAgentSkill](docs/Model/SetAgentSkill.md)
- [SetAgentSkillForAgent200Response](docs/Model/SetAgentSkillForAgent200Response.md)
- [SetLabels](docs/Model/SetLabels.md)
- [SettingCondition](docs/Model/SettingCondition.md)
- [Skill](docs/Model/Skill.md)
- [SkillAgent](docs/Model/SkillAgent.md)
- [SkillCatalogItem](docs/Model/SkillCatalogItem.md)
- [SkillSaveMeta](docs/Model/SkillSaveMeta.md)
- [SkillScript](docs/Model/SkillScript.md)
- [SkillScriptInput](docs/Model/SkillScriptInput.md)
- [SkillVersion](docs/Model/SkillVersion.md)
- [SpamFilterIsDisabled](docs/Model/SpamFilterIsDisabled.md)
- [SpamFilterIsEnabled](docs/Model/SpamFilterIsEnabled.md)
- [SpamProtectionIsDisabled](docs/Model/SpamProtectionIsDisabled.md)
- [SpamProtectionIsEnabled](docs/Model/SpamProtectionIsEnabled.md)
- [SshKey](docs/Model/SshKey.md)
- [SshKeyUsedByInner](docs/Model/SshKeyUsedByInner.md)
- [StartGcScanResponse](docs/Model/StartGcScanResponse.md)
- [StaticRouteIn](docs/Model/StaticRouteIn.md)
- [StaticRouteOut](docs/Model/StaticRouteOut.md)
- [StaticRouteResponse](docs/Model/StaticRouteResponse.md)
- [StaticRoutesResponse](docs/Model/StaticRoutesResponse.md)
- [Statistics](docs/Model/Statistics.md)
- [StatisticsRequestsInner](docs/Model/StatisticsRequestsInner.md)
- [StatisticsTrafficInner](docs/Model/StatisticsTrafficInner.md)
- [Status](docs/Model/Status.md)
- [StatusCompanyInfo](docs/Model/StatusCompanyInfo.md)
- [StopAiSolutionChat](docs/Model/StopAiSolutionChat.md)
- [StreamError](docs/Model/StreamError.md)
- [Subdomain](docs/Model/Subdomain.md)
- [SyncAgentEntityLimits](docs/Model/SyncAgentEntityLimits.md)
- [SyncAgentEntityLimitsLimitsInner](docs/Model/SyncAgentEntityLimitsLimitsInner.md)
- [SyncAgentSkillAgentsVersions200Response](docs/Model/SyncAgentSkillAgentsVersions200Response.md)
- [SyncAgentSkillAgentsVersions200ResponseMeta](docs/Model/SyncAgentSkillAgentsVersions200ResponseMeta.md)
- [SyncAgentSkillVersionsForAgent200Response](docs/Model/SyncAgentSkillVersionsForAgent200Response.md)
- [SyncAiKeyLimits](docs/Model/SyncAiKeyLimits.md)
- [SyncAiKeyLimitsLimitsInner](docs/Model/SyncAiKeyLimitsLimitsInner.md)
- [Tags](docs/Model/Tags.md)
- [TextContent](docs/Model/TextContent.md)
- [TokenPackage](docs/Model/TokenPackage.md)
- [Tool](docs/Model/Tool.md)
- [Tool2](docs/Model/Tool2.md)
- [Tool2Annotations](docs/Model/Tool2Annotations.md)
- [ToolAuthData](docs/Model/ToolAuthData.md)
- [ToolAuthDataParams](docs/Model/ToolAuthDataParams.md)
- [ToolConfigField](docs/Model/ToolConfigField.md)
- [ToolMethod](docs/Model/ToolMethod.md)
- [ToolPrice](docs/Model/ToolPrice.md)
- [ToolTemplate](docs/Model/ToolTemplate.md)
- [ToolTemplateConfigSchema](docs/Model/ToolTemplateConfigSchema.md)
- [ToolsCallParams](docs/Model/ToolsCallParams.md)
- [ToolsCallResult](docs/Model/ToolsCallResult.md)
- [ToolsListResult](docs/Model/ToolsListResult.md)
- [TopLevelDomain](docs/Model/TopLevelDomain.md)
- [TopLevelDomainAllowedBuyPeriodsInner](docs/Model/TopLevelDomainAllowedBuyPeriodsInner.md)
- [TrafficUsage](docs/Model/TrafficUsage.md)
- [TransferStatus](docs/Model/TransferStatus.md)
- [TransferStatusErrorsInner](docs/Model/TransferStatusErrorsInner.md)
- [TransferStorageRequest](docs/Model/TransferStorageRequest.md)
- [URLType](docs/Model/URLType.md)
- [UpdateAdmin](docs/Model/UpdateAdmin.md)
- [UpdateAgent](docs/Model/UpdateAgent.md)
- [UpdateAgentEntityLimit](docs/Model/UpdateAgentEntityLimit.md)
- [UpdateAgentTool](docs/Model/UpdateAgentTool.md)
- [UpdateAiKey](docs/Model/UpdateAiKey.md)
- [UpdateAiKey200Response](docs/Model/UpdateAiKey200Response.md)
- [UpdateAiKeyLimit](docs/Model/UpdateAiKeyLimit.md)
- [UpdateAiSolution](docs/Model/UpdateAiSolution.md)
- [UpdateAppSettings200Response](docs/Model/UpdateAppSettings200Response.md)
- [UpdateAuthRestrictionsByCountriesRequest](docs/Model/UpdateAuthRestrictionsByCountriesRequest.md)
- [UpdateAutoBackup](docs/Model/UpdateAutoBackup.md)
- [UpdateBalancer](docs/Model/UpdateBalancer.md)
- [UpdateBot](docs/Model/UpdateBot.md)
- [UpdateCluster](docs/Model/UpdateCluster.md)
- [UpdateClusterConfiguration](docs/Model/UpdateClusterConfiguration.md)
- [UpdateClusterV2](docs/Model/UpdateClusterV2.md)
- [UpdateClusterV2DiskAutoscaling](docs/Model/UpdateClusterV2DiskAutoscaling.md)
- [UpdateClusterV2MaintenanceSlot](docs/Model/UpdateClusterV2MaintenanceSlot.md)
- [UpdateDatabaseCluster200Response](docs/Model/UpdateDatabaseCluster200Response.md)
- [UpdateDatabaseInstance409Response](docs/Model/UpdateDatabaseInstance409Response.md)
- [UpdateDedicatedServerRequest](docs/Model/UpdateDedicatedServerRequest.md)
- [UpdateDocument](docs/Model/UpdateDocument.md)
- [UpdateDomain](docs/Model/UpdateDomain.md)
- [UpdateDomainAutoProlongation200Response](docs/Model/UpdateDomainAutoProlongation200Response.md)
- [UpdateDomainMailInfoRequest](docs/Model/UpdateDomainMailInfoRequest.md)
- [UpdateDomainNameServers](docs/Model/UpdateDomainNameServers.md)
- [UpdateDomainNameServersNameServersInner](docs/Model/UpdateDomainNameServersNameServersInner.md)
- [UpdateFloatingIp](docs/Model/UpdateFloatingIp.md)
- [UpdateHttpResource](docs/Model/UpdateHttpResource.md)
- [UpdateInstance](docs/Model/UpdateInstance.md)
- [UpdateKafkaConfigParameters](docs/Model/UpdateKafkaConfigParameters.md)
- [UpdateKeyRequest](docs/Model/UpdateKeyRequest.md)
- [UpdateKnowledgebase](docs/Model/UpdateKnowledgebase.md)
- [UpdateMailbox](docs/Model/UpdateMailbox.md)
- [UpdateMailboxV2](docs/Model/UpdateMailboxV2.md)
- [UpdateMailboxV2200Response](docs/Model/UpdateMailboxV2200Response.md)
- [UpdateMaxBot](docs/Model/UpdateMaxBot.md)
- [UpdateNetworkDrive](docs/Model/UpdateNetworkDrive.md)
- [UpdateNotificationSettingsRequest](docs/Model/UpdateNotificationSettingsRequest.md)
- [UpdateNotificationSettingsRequestSettingsInner](docs/Model/UpdateNotificationSettingsRequestSettingsInner.md)
- [UpdateNotificationSettingsRequestSettingsInnerChannels](docs/Model/UpdateNotificationSettingsRequestSettingsInnerChannels.md)
- [UpdatePerson](docs/Model/UpdatePerson.md)
- [UpdateProject](docs/Model/UpdateProject.md)
- [UpdateRetentionRulesIn](docs/Model/UpdateRetentionRulesIn.md)
- [UpdateRule](docs/Model/UpdateRule.md)
- [UpdateS3Backup](docs/Model/UpdateS3Backup.md)
- [UpdateServer](docs/Model/UpdateServer.md)
- [UpdateServerConfigurator](docs/Model/UpdateServerConfigurator.md)
- [UpdateServerDiskBackupRequest](docs/Model/UpdateServerDiskBackupRequest.md)
- [UpdateServerDiskRequest](docs/Model/UpdateServerDiskRequest.md)
- [UpdateServerIPRequest](docs/Model/UpdateServerIPRequest.md)
- [UpdateServerNATRequest](docs/Model/UpdateServerNATRequest.md)
- [UpdateServerOSBootModeRequest](docs/Model/UpdateServerOSBootModeRequest.md)
- [UpdateSettings](docs/Model/UpdateSettings.md)
- [UpdateSkill](docs/Model/UpdateSkill.md)
- [UpdateStorageRequest](docs/Model/UpdateStorageRequest.md)
- [UpdateStorageRequestConfigurator](docs/Model/UpdateStorageRequestConfigurator.md)
- [UpdateStorageUser200Response](docs/Model/UpdateStorageUser200Response.md)
- [UpdateStorageUserRequest](docs/Model/UpdateStorageUserRequest.md)
- [UpdateTool](docs/Model/UpdateTool.md)
- [UpdateVpc](docs/Model/UpdateVpc.md)
- [UploadResult](docs/Model/UploadResult.md)
- [UploadSuccessful](docs/Model/UploadSuccessful.md)
- [UploadSuccessfulResponse](docs/Model/UploadSuccessfulResponse.md)
- [UrlStatus](docs/Model/UrlStatus.md)
- [UserNode](docs/Model/UserNode.md)
- [Valkey](docs/Model/Valkey.md)
- [Vds](docs/Model/Vds.md)
- [VdsDisksInner](docs/Model/VdsDisksInner.md)
- [VdsImage](docs/Model/VdsImage.md)
- [VdsNetworksInner](docs/Model/VdsNetworksInner.md)
- [VdsNetworksInnerIpsInner](docs/Model/VdsNetworksInnerIpsInner.md)
- [VdsOs](docs/Model/VdsOs.md)
- [VdsSoftware](docs/Model/VdsSoftware.md)
- [Vpc](docs/Model/Vpc.md)
- [VpcPort](docs/Model/VpcPort.md)
- [VpcPortService](docs/Model/VpcPortService.md)
- [VpcService](docs/Model/VpcService.md)
- [WorkerPresetOutApi](docs/Model/WorkerPresetOutApi.md)

## Authorization

Authentication schemes defined for the API:
### Bearer

- **Type**: Bearer authentication (JWT)

### AiGatewayKey

- **Type**: Bearer authentication

## Tests

To run the tests, use:

```bash
composer install
vendor/bin/phpunit
```

## Author

info@timeweb.cloud

## About this package

This PHP package is automatically generated by the [OpenAPI Generator](https://openapi-generator.tech) project:

- API version: `1.0.0`
- Build package: `org.openapitools.codegen.languages.PhpClientCodegen`
