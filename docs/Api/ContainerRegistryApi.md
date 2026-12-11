# OpenAPI\Client\ContainerRegistryApi

All URIs are relative to https://api.timeweb.cloud, except if the operation defines another base path.

| Method | HTTP request | Description |
| ------------- | ------------- | ------------- |
| [**createRegistry()**](ContainerRegistryApi.md#createRegistry) | **POST** /api/v1/container-registry | Создание реестра |
| [**deleteRegistry()**](ContainerRegistryApi.md#deleteRegistry) | **DELETE** /api/v1/container-registry/{registry_id} | Удаление реестра |
| [**getRegistries()**](ContainerRegistryApi.md#getRegistries) | **GET** /api/v1/container-registry | Получение списка реестров контейнеров |
| [**getRegistry()**](ContainerRegistryApi.md#getRegistry) | **GET** /api/v1/container-registry/{registry_id} | Получение информации о реестре |
| [**getRegistryGcScanReport()**](ContainerRegistryApi.md#getRegistryGcScanReport) | **GET** /api/v1/container-registry/{registry_id}/gc-scans/{scan_id}/report | Скачивание текстового отчёта сканирования реестра |
| [**getRegistryGcScans()**](ContainerRegistryApi.md#getRegistryGcScans) | **GET** /api/v1/container-registry/{registry_id}/gc-scans | Получение истории сканирований реестра |
| [**getRegistryPresets()**](ContainerRegistryApi.md#getRegistryPresets) | **GET** /api/v1/container-registry/presets | Получение списка тарифов |
| [**getRegistryRepositories()**](ContainerRegistryApi.md#getRegistryRepositories) | **GET** /api/v1/container-registry/{registry_id}/repositories | Получение списка репозиториев |
| [**getRegistryRepositoriesTags()**](ContainerRegistryApi.md#getRegistryRepositoriesTags) | **GET** /api/v1/container-registry/{registry_id}/repositories/tags | Получение списка репозиториев и их тегов |
| [**getRegistryRetentionRules()**](ContainerRegistryApi.md#getRegistryRetentionRules) | **GET** /api/v1/container-registry/{registry_id}/retention-rules | Получение правил политики удаления образов |
| [**startRegistryGcScan()**](ContainerRegistryApi.md#startRegistryGcScan) | **POST** /api/v1/container-registry/{registry_id}/gc-scans | Запуск ручного сканирования реестра |
| [**updateRegistry()**](ContainerRegistryApi.md#updateRegistry) | **PATCH** /api/v1/container-registry/{registry_id} | Обновление информации о реестре |
| [**updateRegistryRetentionRules()**](ContainerRegistryApi.md#updateRegistryRetentionRules) | **PUT** /api/v1/container-registry/{registry_id}/retention-rules | Сохранение правил политики удаления образов |


## `createRegistry()`

```php
createRegistry($registry_in): \OpenAPI\Client\Model\RegistryResponse
```

Создание реестра

Чтобы создать реестр, отправьте POST-запрос на `/api/v1/container-registry`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_in = new \OpenAPI\Client\Model\RegistryIn(); // \OpenAPI\Client\Model\RegistryIn

try {
    $result = $apiInstance->createRegistry($registry_in);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->createRegistry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_in** | [**\OpenAPI\Client\Model\RegistryIn**](../Model/RegistryIn.md)|  | |

### Return type

[**\OpenAPI\Client\Model\RegistryResponse**](../Model/RegistryResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `deleteRegistry()`

```php
deleteRegistry($registry_id)
```

Удаление реестра

Чтобы удалить реестр, отправьте DELETE-запрос в `/api/v1/container-registry/{registry_id}`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 56; // int | ID реестра

try {
    $apiInstance->deleteRegistry($registry_id);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->deleteRegistry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра | |

### Return type

void (empty response body)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistries()`

```php
getRegistries(): \OpenAPI\Client\Model\RegistriesResponse
```

Получение списка реестров контейнеров

Чтобы получить список реестров, отправьте GET-запрос на `/api/v1/container-registry`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getRegistries();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistries: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\RegistriesResponse**](../Model/RegistriesResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistry()`

```php
getRegistry($registry_id): \OpenAPI\Client\Model\RegistryResponse
```

Получение информации о реестре

Чтобы получить информацию о реестре, отправьте GET-запрос в `/api/v1/container-registry/{registry_id}`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 56; // int | ID реестра

try {
    $result = $apiInstance->getRegistry($registry_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра | |

### Return type

[**\OpenAPI\Client\Model\RegistryResponse**](../Model/RegistryResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistryGcScanReport()`

```php
getRegistryGcScanReport($registry_id, $scan_id, $lang, $tz): \SplFileObject
```

Скачивание текстового отчёта сканирования реестра

Чтобы скачать `.txt`-отчёт по выбранному сканированию с перечнем тегов к удалению, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/gc-scans/{scan_id}/report`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 1; // int | ID реестра контейнеров
$scan_id = 1; // int | ID сканирования
$lang = RU; // string | Язык отчёта
$tz = Europe/Moscow; // string | IANA-таймзона для форматирования даты в отчёте

try {
    $result = $apiInstance->getRegistryGcScanReport($registry_id, $scan_id, $lang, $tz);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistryGcScanReport: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра контейнеров | |
| **scan_id** | **int**| ID сканирования | |
| **lang** | **string**| Язык отчёта | [optional] [default to &#39;RU&#39;] |
| **tz** | **string**| IANA-таймзона для форматирования даты в отчёте | [optional] [default to &#39;Europe/Moscow&#39;] |

### Return type

**\SplFileObject**

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `text/plain`, `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistryGcScans()`

```php
getRegistryGcScans($registry_id, $limit, $offset): \OpenAPI\Client\Model\GcScansListResponse
```

Получение истории сканирований реестра

Чтобы получить пагинированный список завершённых ручных сканирований реестра контейнеров и флаг текущего выполнения `is_running`, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/gc-scans`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 1; // int | ID реестра контейнеров
$limit = 10; // int | Размер страницы
$offset = 0; // int | Смещение страницы

try {
    $result = $apiInstance->getRegistryGcScans($registry_id, $limit, $offset);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistryGcScans: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра контейнеров | |
| **limit** | **int**| Размер страницы | [optional] [default to 10] |
| **offset** | **int**| Смещение страницы | [optional] [default to 0] |

### Return type

[**\OpenAPI\Client\Model\GcScansListResponse**](../Model/GcScansListResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistryPresets()`

```php
getRegistryPresets(): \OpenAPI\Client\Model\SchemasPresetsResponse
```

Получение списка тарифов

Чтобы получить список тарифов, отправьте GET-запрос в `/api/v1/container-registry/presets`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);

try {
    $result = $apiInstance->getRegistryPresets();
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistryPresets: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

This endpoint does not need any parameter.

### Return type

[**\OpenAPI\Client\Model\SchemasPresetsResponse**](../Model/SchemasPresetsResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistryRepositories()`

```php
getRegistryRepositories($registry_id): \OpenAPI\Client\Model\RepositoriesResponse
```

Получение списка репозиториев

Чтобы получить список репозиториев, отправьте GET-запрос в `/api/v1/container-registry/{registry_id}/repositories`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 56; // int | ID реестра

try {
    $result = $apiInstance->getRegistryRepositories($registry_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistryRepositories: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра | |

### Return type

[**\OpenAPI\Client\Model\RepositoriesResponse**](../Model/RepositoriesResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistryRepositoriesTags()`

```php
getRegistryRepositoriesTags($registry_id): \OpenAPI\Client\Model\RepositoriesTagsResponse
```

Получение списка репозиториев и их тегов

Чтобы получить облегчённый список репозиториев и имён их тегов без метаданных манифестов, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/repositories/tags`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 1; // int | ID реестра контейнеров

try {
    $result = $apiInstance->getRegistryRepositoriesTags($registry_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistryRepositoriesTags: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра контейнеров | |

### Return type

[**\OpenAPI\Client\Model\RepositoriesTagsResponse**](../Model/RepositoriesTagsResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `getRegistryRetentionRules()`

```php
getRegistryRetentionRules($registry_id): \OpenAPI\Client\Model\RetentionRulesListResponse
```

Получение правил политики удаления образов

Чтобы получить список правил политики удаления (GC) реестра контейнеров, отправьте GET-запрос на `/api/v1/container-registry/{registry_id}/retention-rules`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 1; // int | ID реестра контейнеров

try {
    $result = $apiInstance->getRegistryRetentionRules($registry_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->getRegistryRetentionRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра контейнеров | |

### Return type

[**\OpenAPI\Client\Model\RetentionRulesListResponse**](../Model/RetentionRulesListResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `startRegistryGcScan()`

```php
startRegistryGcScan($registry_id): \OpenAPI\Client\Model\StartGcScanResponse
```

Запуск ручного сканирования реестра

Чтобы асинхронно запустить пробное (`dry-run`) сканирование реестра без удаления образов, отправьте POST-запрос на `/api/v1/container-registry/{registry_id}/gc-scans`. Статус завершения можно отслеживать через GET-запрос на `/api/v1/container-registry/{registry_id}/gc-scans` по полю `is_running`.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 1; // int | ID реестра контейнеров

try {
    $result = $apiInstance->startRegistryGcScan($registry_id);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->startRegistryGcScan: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра контейнеров | |

### Return type

[**\OpenAPI\Client\Model\StartGcScanResponse**](../Model/StartGcScanResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: Not defined
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateRegistry()`

```php
updateRegistry($registry_id, $registry_edit): \OpenAPI\Client\Model\RegistryResponse
```

Обновление информации о реестре

Чтобы обновить информацию о реестре, отправьте PATCH-запрос в `/api/v1/container-registry/{registry_id}`

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 56; // int | ID реестра
$registry_edit = new \OpenAPI\Client\Model\RegistryEdit(); // \OpenAPI\Client\Model\RegistryEdit

try {
    $result = $apiInstance->updateRegistry($registry_id, $registry_edit);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->updateRegistry: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра | |
| **registry_edit** | [**\OpenAPI\Client\Model\RegistryEdit**](../Model/RegistryEdit.md)|  | |

### Return type

[**\OpenAPI\Client\Model\RegistryResponse**](../Model/RegistryResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)

## `updateRegistryRetentionRules()`

```php
updateRegistryRetentionRules($registry_id, $update_retention_rules_in): \OpenAPI\Client\Model\RetentionRulesResponse
```

Сохранение правил политики удаления образов

Чтобы полностью обновить правила политики удаления (GC) реестра контейнеров, отправьте PUT-запрос на `/api/v1/container-registry/{registry_id}/retention-rules`. Передача пустого массива `rules: []` удаляет все правила.

### Example

```php
<?php
require_once(__DIR__ . '/vendor/autoload.php');


// Configure Bearer (JWT) authorization: Bearer
$config = OpenAPI\Client\Configuration::getDefaultConfiguration()->setAccessToken('YOUR_ACCESS_TOKEN');


$apiInstance = new OpenAPI\Client\Api\ContainerRegistryApi(
    // If you want use custom http client, pass your client which implements `GuzzleHttp\ClientInterface`.
    // This is optional, `GuzzleHttp\Client` will be used as default.
    new GuzzleHttp\Client(),
    $config
);
$registry_id = 1; // int | ID реестра контейнеров
$update_retention_rules_in = new \OpenAPI\Client\Model\UpdateRetentionRulesIn(); // \OpenAPI\Client\Model\UpdateRetentionRulesIn

try {
    $result = $apiInstance->updateRegistryRetentionRules($registry_id, $update_retention_rules_in);
    print_r($result);
} catch (Exception $e) {
    echo 'Exception when calling ContainerRegistryApi->updateRegistryRetentionRules: ', $e->getMessage(), PHP_EOL;
}
```

### Parameters

| Name | Type | Description  | Notes |
| ------------- | ------------- | ------------- | ------------- |
| **registry_id** | **int**| ID реестра контейнеров | |
| **update_retention_rules_in** | [**\OpenAPI\Client\Model\UpdateRetentionRulesIn**](../Model/UpdateRetentionRulesIn.md)|  | |

### Return type

[**\OpenAPI\Client\Model\RetentionRulesResponse**](../Model/RetentionRulesResponse.md)

### Authorization

[Bearer](../../README.md#Bearer)

### HTTP request headers

- **Content-Type**: `application/json`
- **Accept**: `application/json`

[[Back to top]](#) [[Back to API list]](../../README.md#endpoints)
[[Back to Model list]](../../README.md#models)
[[Back to README]](../../README.md)
